Question for PETER: Do we also track the replication information within INode?

A: yes

Question for PETER: The BlockManager and BlockMap are also inherently tied to the INodes. So we will have to work closely with the BlockManager team to make sure we are properly tracking the block -> file and file -> block mappings.  (is this true?) Oh, no I was wondering if it was true that our code touches block manager lol.

Question: Do we actually need to acquire a read lock on F's INode when reading a file? It seems like we just lock on FSNamesytem and FSDir. 

Note: Creating a file can ... create a file or overwrite one. 

# Namespace Manager 
## Overview
The namespace manager will handle all the metadata regarding the namespace of the file system. It will basically use a tree of INode's to track the directory structure of the filesystem. Within this directory structure, we will track namespace, access permissions, access times, and disk utilization. The namespace manager must also properly synchronize namespace operations such as file creation or deletion among concurrent accesses.

The namespace manager will work closely with the Operation Log to ensure that all its in memory data structures are persisted to disk and can be recovered in the case of server restarts. 

## Main Classes

INode: Each INode will track attributes like permissions, modification and access times, namespace and disk space quotas. The file system layout is treated like a tree. These INodes are easily serialized to disk. 

FSDirectory: Keeps track of the system's file directory state. It will also keep the file->chunks mapping always up to date and persisted. This is the core component of the NameSpace Manager.

FSImage: A persisted version of the file system state that is used for checkpointing and operation logging for namespace edits. 

FSNamesystem: does the actual bookkeeping work for the DataNodes.
It tracks several important tables. 
1)  valid fsname --> blocklist  (kept on disk, logged)
2)  Set of all valid blocks (inverted #1)
3)  block --> machinelist (kept in memory, rebuilt dynamically from reports)
4)  machine --> blocklist (inverted #2)
5)  LRU cache of updated-heartbeat machines

Not all of these functions necessarily belong to the Namespace Manager, but we must be aware of all the changes and how they are persisted / accessed. 

## Interactions with Operation Log

The namespace information and file->chunk mapping must be durable, which means that we must coordinate with the Operation Log. A set of possible Edits will have to be determined for us to correctly rebuild the metadata on NameNode server restart. 

## Use Cases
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

- Client wants to read a file F at position p for l bytes.
  - FSNamesytem::getBlockLocations
    - acquires read lock on FSNamesystem
     - acquires read lock on FSDirectory
     - asks the BlockManager for the blocks corresponding to the segment to be read in F
     - releases read lock on FSDirectory
     - releases read lock on FSNamesystem
     - returns the blocks, sorted by distance to the client

- Client wants to open or close some file F.
 - Namespace manager must:
  - Ensure F exists.
  - Acquire the read lock for INode of F.
  - Check permissions for the client's access to the file and revoke if inadequate
  - Release locks.
- Client attempts to read or write some file F.
 - Namespace manager must:
   - Ensure that F exists.
    - Acquire a read lock the INode record for F.
    - Translate F into a collection of block numbers and return, releasing locks..
- Client attempts to rename, delete or create a file or folder F.
 - Namespace manager must:
   - For rename or delete, ensure F exists. For creation, ensure F does not exist.
    - Acquire a write lock on F, and a read lock on the containing folder.
    - Perform the rename, delete, or create operation.
    - Revoke all current leases to F.
    - Ensure that the operation log commits the change.
    - Return and release locks.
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