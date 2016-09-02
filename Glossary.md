**Chunk** : See block

**Lease** : A lock for writing on a specific file   

**Heartbeat** :

**NameNode (NN)** : See NameNode overview 

**DataNode (DN)** :

**INode** : Namenode internal structure that record attributes like permissions, modification and access times, namespace and disk space quotas. One per file and folder.

**Operation Log** : A file on disk that keeps track of all operations/edits of namenode metadata.

**Checkpointing** : A periodic process, triggered either after a certain elapsed time since the last checkpoint or after a certain number of transactions to the editlog, which creates a new fsimage from an old fsimage and the editlog.

**Snapshot** : A point-in-time copy of the contents of the filesystem

**Journal** :  a write-ahead log that records changes to HDFS.
  * What types of changes?

**Block** :

**BlockReport** :

**High Availability (HA)** : A mode of operation HDFS in which two separate machines are configured as NameNodes, one designated as *Active* and the other *Standby*. The active NameNode manages all client operations and the standby NameNode acts as a slave maintaining enough state to serve as a fast failover.

**Namespace** : The set of all filenames and all their corresponding INodes.

**Operation** : 