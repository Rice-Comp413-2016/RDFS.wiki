Operation Log

**Several key concepts**:
* inodes: Namenode internal structure that record attributes like permissions, modification and access times, namespace and * disk space quotas.
* image: inodes and the list of blocks that define the metadata of the name system. (kept in RAM).
* checkpoint: The persistent record of the image stored in the NameNode's local native filesystem. 
* journal: a write-ahead log that records changes to HDFS.

**Main methods**:
- 

