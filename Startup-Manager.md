## Overview
On startup, a namenode does the following operations in order (note that this is all in safe mode, a mode which means the filesystem does not do any data block replication or deletion):

1. Read the fsimage file, which is a file on the host filesystem that holds all information about the namenode's namespace (e.g. mapping of blocks to files, etc.)
2. Reads the edit log (a file like fsimage) and applies all transactions therein to the in-memory representation of fsimage to get the file system metadata up to date.
3. The filesystem checkpoints. This consists of flushing the new fsimage to the disk and truncating the edit log, since all of those transactions have been applied to the new fsimage sitting on the host filesystem.
4. The system remains in safe mode until a sufficient number of safely replicated datablocks check in with the namenode (each datablock has a configured minimum number of replicas to be considered "safely replicated"). These come in the form of "Blockreport" messages from the datanodes. The system also accepts heartbeats from datanodes at this time.

After the conditions of step 4 are satisfied, the system exits safemode after waiting thirty seconds and then begins replicating or deleting blocks as necessary.

A block report contains the block ID [unique id which identifies a block], the generation stamp [an integer that is incremented each time the block is appended to, to track versions] and the length [the size of the file] for each block replica the server hosts.

* How do the datanodes know that they should send you their block reports...do you request them? 
The namenode periodically receives both heartbeats and blockreports from the datanodes, thus there is no special method through which a namenode "requests" blockreports. The datanodes should be sending them periodically regardless of whether or not the namenode is down or up, so when the namenode comes back online it'll start receiving the blockreports again.

## Questions

## Classes

* NameNode.java - 
* FSNameSystem.java - loads FSImage from disk and maintains filesystem metadata
* FSImage.java - 
* FSEditLog.java - 

## References
https://hadoop.apache.org/docs/r1.2.1/hdfs_design.html
http://hortonworks.com/blog/understanding-namenode-startup-operations-in-hdfs/
http://www.aosabook.org/en/hdfs.html
http://blog.cloudera.com/blog/2009/07/file-appends-in-hdfs/

## Comments
* Find the classes associated with some of this stuff
* Talk to BlockManager to fledge out details of when to replicate/not replicate as a result of safe mode
* "Reads the edit log (a file like fsimage) and applies all transactions therein to the in-memory representation of fsimage to get the file system metadata up to date." Is the startup manager responsible for this functionality or does it exist elsewhere (like do the Operation Log people have the functionality to replay transactions to get stuff up to date)
