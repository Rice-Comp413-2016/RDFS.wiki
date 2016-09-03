**fsImage**

**Chunk** : See block

**Lease** : A lock for writing on a specific file   

**Heartbeat** : [Heartbeats](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/Heartbeats)

**NameNode (NN)** : See NameNode overview 

**DataNode (DN)** :

**INode** : Namenode internal structure that record attributes like permissions, modification and access times, namespace and disk space quotas. One per file and folder.

**Operation Log** : The "Operation Log" is a GFS concept defined as: "a historical record of critical metadata changes". In HDFS there are two constructs which keep track of all operations/edits of name node metadata, the EditLog and the FsImage

**EditLog** : A transaction log which persistently records every change that occurs to file system metadata

**FsImage** : A file containing the entire file system namespace, including the mapping of blocks to files and file system properties

**Checkpointing** : A periodic process, triggered either after a certain elapsed time since the last checkpoint or after a certain number of transactions to the editlog, which creates a new fsimage from an old fsimage and the editlog.

**Snapshot** : A read-only point-in-time copy of the file system. Snapshots can be taken on a subtree of the file system or the entire file system. Some common use cases of snapshots are data backup, protection against user errors and disaster recovery.

**Journal** :  a write-ahead log that records changes to HDFS.

**Block** : A file chunk of usually 64 MB that is stored on various data nodes based on its block placement policy

**Lock (as used in NamespaceManager)** : a lock on certain metadata (like locking changing a directory name)

**BlockReport** : a simple datatype used by the datanode to tell the namenode what blocks it has replicated

**High Availability (HA)** : A mode of operation HDFS in which two separate machines are configured as NameNodes, one designated as *Active* and the other *Standby*. The active NameNode manages all client operations and the standby NameNode acts as a slave maintaining enough state to serve as a fast failover.

**Namespace** : The set of all filenames and all their corresponding INodes.

**Operation (as used by the operation log)** : [List of ops](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/FSEditLogOpCodes.java)