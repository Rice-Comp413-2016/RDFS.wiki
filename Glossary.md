**Chunk** : See block

**Lease** : A lock for writing on a specific file   

**Heartbeat** :

**NameNode** : See NameNode overview 

**DataNode** :

**INode** : Namenode internal structure that record attributes like permissions, modification and access times, namespace and disk space quotas. One per file and folder.

**Operation Log** : A file on disk that keeps track of all operations/edits of namenode metadata.

**Checkpointing** : A periodic process, triggered either after a certain elapsed time since the last checkpoint or after a certain number of transactions to the editlog, which creates a new fsimage from an old fsimage and the editlog.

**Snapshot** : A point-in-time copy of the contents of the filesystem

**Journal** :  a write-ahead log that records changes to HDFS.
  * What types of changes?

**Block** :

**BlockReport** :

**Ha** : 

**Namespace** : The set of all filenames and all their corresponding INodes.

**Operation** : 
