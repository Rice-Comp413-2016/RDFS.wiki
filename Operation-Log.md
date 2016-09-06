# Operation Log
## Overview
The NameNode is "responsible for storing the HDFS namespace, including the
directory tree, file permissions, and the mapping of files to block IDs. It’s
important that this metadata (and all changes to it) are safely persisted to
stable storage for fault tolerance. The filesystem metadata is stored in two
different constructs: "
### FsImage
* represents a point-in-time copy of the FS's metadata
* efficient to read, but unsuitable for making small incremental updates, since
  it is on disk

### EditLog
* whenever the namespace is modified, the EditLog is updated to reflect that
  change

In GFS: "The operation log contains a historical record of critical metadata changes." In HDFS, the combination of the FsImage and the EditLog achieve the same goal.

It is important to note that the FsImage and the EditLog are stored as regular files in the host filesystem, but they also have in-memory representations to allow for fast access. When the NameNode starts up, it reads the FsImage and EditLog from disk, applies all the transactions from the EditLog to the in-memory representation of the FsImage, and flushes out this new version into a new FsImage on disk. It can then truncate the old EditLog because its transactions have been applied to the persistent FsImage. This process is called a checkpoint (see section below).

## Several key concepts
* inodes: Namenode internal structure that record attributes like permissions, modification and access times, namespace and disk space quotas.
  - are inodes on a per file basis? PETER: yes, one INode per file and folder
* image: inodes and the list of blocks that define the metadata of the name system. (kept in RAM).
* checkpoint: The persistent record of the image stored in the NameNode's local native filesystem. 
* journal: a write-ahead log that records changes to HDFS.

**Difference between checkpoint and operation log:** 
* checkpoint is stored on disk and will **not** be changed by the NameNode; a new file is written when a checkpoint is created during restart, when requested by the administrator, or by the CheckpointNode. 
* operation log is a file that stores all operations that hdfs perform, starting from a transactionId. This file is constantly written and flushed to disk. In case of namenode failure, the most recent checkpoint and operation log will be used together to recover a namenode.

## Main Classes
**At a high level: FSEditLog uses JournalManager to manage several journals, and writes all transactions to disk using EditLogOutputStream.**
- EditLogInputStream 
  - Reads edits/operations from a file
  - A file can be on the disk or a url
  - scan and validate the file
  - get next operations
  - get transection id for each operation
- EditLogOutputStream 
 - Writes edits/operations to a file
 - Init file object, output buffers, write headers
 - Flush and sync all contents from butter to fp
 - Format of a transaction
    - the opcode (byte)
    - the transaction id (long)
    - the actual Writables for the transaction

- JournalManager
 - An interface that defines high-level functions of Journal 
 - support write, close and rollback 
 - uses EditLogOutputStream to write to disk

- FSEditLog
 **This class is pretty long and I'm still understanding how each method works**
 - Main class that maintains a log of the namespace modifications
 - State machine designs 
   - Uninitialized state at first
   - In_segment (ready to be written)
   - Between_Log_SEGMENT (no written allowed)
 - editsDirs
   - The edit directories that are shared between primary and secondary.
   - each journal is responsible for one directory
 - supports synchronization

- FSEditLogLoader
  - This class Load an edit log, and apply the changes to the in-memory structure.
  - recover fsimage and editlog.

# Checkpointing

Checkpointing is triggered by one of the following conditions:

1. if enough time has elapsed since the last checkpoint, as defined by `dfs.namenode.checkpoint.period`
2. if enough new EditLog transactions have accumulated, as defined by `dfs.namenode.checkpoint.txns`

The checkpointing node periodically checks if either of these conditions are met (`dfs.namenode.checkpoint.check.period`), and if so, creates checkpoints of the namespace. It downloads FsImage and edits from the active NameNode, merges them locally, and uploads the new image back to the active NameNode. The Checkpoint node usually runs on a different machine than the NameNode since its memory requirements are on the same order as the NameNode. The Checkpoint node is started by bin/hdfs namenode -checkpoint on the node specified in the configuration file.

The state of the NameNode can always be restored (after a crash, at start up, etc.) by using both the FsImage and the EditLog. The FsImage is first loaded, then all of the operations in the EditLog can be replayed to catch up to the most recent state of the namesystem.

![](http://blog.cloudera.com/wp-content/uploads/2014/02/checkpointing2.png)

**Checkpointing creates a new FsImage from an old FsImage and the EditLog**

Since checkpointing is an I/O- and CPU-intensive operation, during a checkpoint:
* the namesystem needs to restrict concurrent access from other users
* rather than pausing the active NameNode to perform a checkpoint, HDFS defers it to either the SecondaryNameNode or Standby NameNode, depending on whether NameNode high-availability is configured
* the mechanics of checkpointing differs depending on if NameNode high-availability is configured, see [here](http://blog.cloudera.com/blog/2014/03/a-guide-to-checkpointing-in-hadoop/) for more details

# Snapshots
Whereas a checkpoint is a point-in-time copy of the operation log, a snapshot is a point-in-time copy of the actual contents of the filesystem.

* Snapshots can be taken of a sub-tree of the filesystem, or the entire filesystem
* Successive snapshots only consume as much disk space as the size of the delta between the current state of the filesystem and the previous snapshot
* Nested snapshottable directories are not allowed, that is if a directory is already set to be snapshot, then no sub-directory of that directory can be snapshot

** TODO: maybe snapshots should be moved somewhere else

## Questions:
- How does FSEditLog interact with namenode? 
- How are operations added to the journal?  

## Resource Links
[A Guide to Checkpointing in Hadoop](http://blog.cloudera.com/blog/2014/03/a-guide-to-checkpointing-in-hadoop/)

## Code Links
[Checkpointer.java](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/Checkpointer.java)

## Comments
* From my research, everything in here looks good -- I found a useful link for more nitty gritty details about the format of metadata (http://hortonworks.com/blog/hdfs-metadata-directories-explained/)
* Add terms to glossary 
* Not clear on what operations are added to the journal -- only metadata operations, or also stuff like read/write? If the latter, how do we have that information if the client can communicate directly with the datanodes to read/write (which is how I understand it). 
    - Only the metadata associated with the client's operation is recorded. Since the NN maintains the file to block mapping and the block to DN mapping, if an operation (a write for example) affects that information, than those internally managed data structures will also be updated. For example, if a client writes to a file, but there is more data to write than can fit in the existing block(s) associated with the file, a new block will need to be associated with that file. I think is the sort of information that is managed by the NN in the OpLog, but we will need to do some more research to figure out the exact semantics of how this works and what the actual format of the OpLog is.
* What defines an operation 
    - An operation is any filesystem action that modifies the state of the filesystem. The EditLog OPs are implemented in the [FSEditLogOP.java](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/FSEditLogOp.java) class.
 - Complete list can be found here https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/FSEditLogOpCodes.java