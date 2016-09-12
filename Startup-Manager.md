## By Kyler

## Overview
On startup, a namenode does the following operations in order (note that this is all in safe mode, a mode which means the filesystem does not do any data block replication or deletion):

1. Read the fsimage file, which is a file on the host filesystem that holds all information about the namenode's namespace (e.g. mapping of blocks to files, etc.)
2. Reads the edit log (a file like fsimage) and applies all transactions therein to the in-memory representation of fsimage to get the file system metadata up to date.
3. The filesystem checkpoints. This consists of flushing the new fsimage to the disk and truncating the edit log, since all of those transactions have been applied to the new fsimage sitting on the host filesystem.
4. The system remains in safe mode until a sufficient number of safely replicated datablocks check in with the namenode (each datablock has a configured minimum number of replicas to be considered "safely replicated"). These come in the form of "Blockreport" messages from the datanodes. The system also accepts heartbeats from datanodes at this time.

After the conditions of step 4 are satisfied, the system exits safemode after waiting thirty seconds and then begins replicating or deleting blocks as necessary.

A block report contains the block ID [unique id which identifies a block], the generation stamp [an integer that is incremented each time the block is appended to, to track versions] and the length [the size of the file] for each block replica the server hosts.

## Questions


* How do the datanodes know that they should send you their block reports...do you request them? 

The namenode periodically receives both heartbeats and blockreports from the datanodes, thus there is no special method through which a namenode "requests" blockreports. The datanodes should be sending them periodically regardless of whether or not the namenode is down or up, so when the namenode comes back online it'll start receiving the blockreports again.

* "Reads the edit log (a file like fsimage) and applies all transactions therein to the in-memory representation of fsimage to get the file system metadata up to date." Is the startup manager responsible for this functionality or does it exist elsewhere (like do the Operation Log people have the functionality to replay transactions to get stuff up to date)

Since there isn't really a "startup manager", this operation will be decoupled from the conception of a manager, and thus operation log people would have the same ability to replay the edit log onto an image. 

* Why does it wait 30 seconds before going out of safe mode? What does it do in that time?

I cannot find any documentation for why this is a feature. It does the same thing, i.e. accepting blockreports and heartbeats from datanodes.

* Does the client have any sort of access to the filesystem while the name node is in safemode? Can it still read files in safe mode?

Yes. Safemode essentially means that the filesystem is read-only, so client reads are permitted.

* What will happen if a client tries to create or modify a file while in safe mode? will the operations be discarded? Or will they be queued to be processed after the name node is out of safe mode?

There is no mention of queuing/saving -- it appears that all such requests are just rejected until the filesystem has left safemode.

## Classes

* NameNode.java - not *exactly* related, but the initialization here sets the ball rolling for all the other stuff to happen (there is no startup manager really - this all just happens at bootstrap time of NameNode)
* FSNameSystem.java - maintains filesystem metadata (holds a reference to FSImage)
* FSImage.java - responsible for actually reading the image from the disk 
* FSEditLog.java - responsible for reading the edit log from the disk and maintaining filesystem events

## References
https://hadoop.apache.org/docs/r1.2.1/hdfs_design.html

http://hortonworks.com/blog/understanding-namenode-startup-operations-in-hdfs/

http://www.aosabook.org/en/hdfs.html

http://blog.cloudera.com/blog/2009/07/file-appends-in-hdfs/

## Comments