# Checkpointing and Snapshots

## Overview
The NameNode is "responsible for storing the HDFS namespace, including the
directory tree, file permissions, and the mapping of files to block IDs. It’s
important that this metadata (and all changes to it) are safely persisted to
stable storage for fault tolerance. The filesystem metadata is stored in two
different constructs: "

### fsimage
* Represents a point-in-time snapshot of the FS's metadata
* efficient to read, but unsuitable for making small inremental updates, since
  it is on disk

### editlog
* whenever the namespace is modified, the editlog is updated to reflect that
  change

The state of the NameNode can always be restored (after a crash, at start up, etc.) by using both the fsimage and the editlog. The fsimage is first loaded, then all of the operations in the editlog can be replayed to catch up to the most recent state of the namesystem.

![](http://blog.cloudera.com/wp-content/uploads/2014/02/checkpointing2.png)

**Checkpointing creates a new fsimage from an old fsimage and the editlog**

## Checkpointing
Checkpointing is triggered by one of the following conditions:

1. if enough time has elapsed since the last checkpoint, as defined by `dfs.namenode.checkpoint.period`
2. if enough new edit log transactions have accumulated, as defined by `dfs.namenode.checkpoint.txns`

The checkpointing node periodically checks if either of these conditions are met (`dfs.namenode.checkpoint.check.period`), and if so, kicks off the checkpointing process.

Since checkpointing is an I/O- and CPU-intensive operation, during a checkpoint:
* the namesystem needs to restrict concurrent access from other users
* rather than pausing the active NameNode to perform a checkpoint, HDFS defers it to either the SecondaryNameNode or Standby NameNode, depending on whether NameNode high-availability is configured
* the mechanics of checkpointing differs depending on if NameNode high-availability is configured, see [here](http://blog.cloudera.com/blog/2014/03/a-guide-to-checkpointing-in-hadoop/) for more details

## Snapshots
Whereas a checkpoint is a point-in-time copy of the operation log, a snapshot is a point-in-time copy of the actual contents of the filesystem.

* Snapshots can be taken of a sub-tree of the filesystem, or the entire filesystem
* Successive snapshots only consume as much disk space as the size of the delta between the current state of the filesystem and the previous snapshot
* Nested snapshottable directories are not allowed, that is if a directory is already set to be snapshot, then no sub-directory of that directory can be snapshot

## Resource Links
[A Guide to Checkpointing in Hadoop](http://blog.cloudera.com/blog/2014/03/a-guide-to-checkpointing-in-hadoop/)
## Code Links
[Checkpointer.java](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/Checkpointer.java)