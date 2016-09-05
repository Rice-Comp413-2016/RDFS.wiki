# Namespace Manager 
## Overview
The namespace manager will handle all the metadata regarding the namespace of the file system. It will basically use a tree of INode's to track the directory structure of the filesystem. Within this directory structure, we will track namespace, access permissions, access times, and disk utilization. The namespace manager must also properly synchronize namespace operations such as file creation or deletion among concurrent accesses.

The namespace manager will work closely with the Operation Log to ensure that all its in memory data structures are persisted to disk and can be recovered in the case of server restarts. 

## Interactions with Operation Log

The namespace information and file->chunk mapping must be durable, which means that we must coordinate with the Operation Log. A set of possible Edits will have to be determined for us to correctly rebuild the metadata on NameNode server restart. 

## Use Cases 
### Use Cases Overview

Most use cases of FSNameSystem (the primary class for the Namespace Manager) follow a similar pattern:

1. Acquire a read/write lock on the FSNameSystem
2. Throw an exception if the operation is not allowed with the HA context
3. Throw an exception if the NameNode is still in safe mode
4. Run the actual operation: createSnapshot, delete, mkdir, etc...
   1. Acquire the corresponding directory read/write lock
   2. Run the operation
   3. Release the corresponding directory read/write lock
5. Release FSNameSystem read/write lock
6. Sync the edit log which was likely modified by task 4.2 (Run the operation)

### Use Cases Examples

- Client wants to create a file F with replication factor R and block size B. 
 - FSNamesystem::startFileInt
   - acquires a write lock on FSNamesytem
    - checks that R is within the acceptable bounds set by BlockManager
    - checks that B is not smaller than minBlockSize
    - acquires a write lock on FSDirectory
    - creates ancestor directories specified in the path, if they don't exist
    - creates a new INodeFile for F and adds it to FSDirectory
    - LeaseManager creates a lease for F and client
    - releases the write lock on FSDirectory
    - releases the write lock on FSNamesystem

- Client wants to locate a segment of File F from position P to P + L.
  - FSNamesytem::getBlockLocations
    - acquires read lock on FSNamesystem
     - acquires read lock on FSDirectory
     - asks the BlockManager for the blocks corresponding to the segment to be read in F
     - releases read lock on FSDirectory
     - releases read lock on FSNamesystem
     - returns the blocks, sorted by distance to the client
- Client wants to delete a Source S.
  - Acquire FSNameSystem write lock
  - Check whether we are in safe mode
  - Run FSDirDeleteOp.delete
    - Check directory permissions
    - Recursively delete the directory from the lowest files/directories and moving up the directory structure
        - Delete Directory:
            - Acquire Directory write lock
            - Check if we have permissions to delete
            - Modify snapshot tracking for the deleted directory
            - Delete the INode
            - Update the edit logs with the delete operation
            - Remove the files from BlockManager:
            - Invalidate the blocks
            - Remove leases and INodes for this directory
        - Delete File:
            - Acquire File write lock
            - Modify snapshot tracking for the deleted files
            - Update the edit logs with the delete operation
            - Remove the files from BlockManager:
            - Invalidate the blocks
            - Remove leases and INodes for this directory
  - Sync the edit log
  - Release FSNameSystem write lock
  - Lazy removal of blocks with removeBlocks()

- Snapshot system decides to create a snapshot of the namespace.
 - Namespace manager must:
   - Acquire read locks on all files and folders.
    - Serialize and record all FSDirectories, which contain INode objects for each file and folder.
    - Return and release locks.

## INode Data Structure
The directory state is stored in a tree-like structure of INodes. The basic 
INode stores the following information:

1. Name
2. Parent
3. Mod time
4. Access time
5. Permissions
6. Quota (2 types of quotas: name and space. Name quota: limit on number of files and directories rooted at any given inode. Space quota: as it sounds, a limit on the number of bytes consumed by files residing in the tree rooted at this directory)

There are two primary types of INodes. 
INodeFile:

1. BlockInfo List 
2. Replication factor
3. Block sizes
4. Which block to currently append to

INodeDirectory:

1. Children

INodeFile stores an array of BlockInfo about a given file
BlockInfo contains information on:

1. Replication factor
2. Block collection id
3. DataNode Storage Info: (which nodes it is held on)

Question: 
Do INodes/BlockInfo contain info on which files are currently open/closed

## Questions

## Comments
*  If a client attempts to write to a file F, you should maybe interact with LeaseManager to either 1) make sure this client has a lock for the file or 2) try and get the client a lock for the file, or is this not your job? 
Yes, that's a good point: all namespace ops that also touch data will need to revoke outstanding leases.

##References

https://hadoop.apache.org/docs/r2.7.2/hadoop-project-dist/hadoop-hdfs/HdfsQuotaAdminGuide.html