# Several key concepts
* inodes: Namenode internal structure that record attributes like permissions, modification and access times, namespace and * disk space quotas.
* image: inodes and the list of blocks that define the metadata of the name system. (kept in RAM).
* checkpoint: The persistent record of the image stored in the NameNode's local native filesystem. 
* journal: a write-ahead log that records changes to HDFS.

**Difference between checkpoint and Journal:** 
* checkpoint is stored on disk will **not** be changed by the NameNode; a new file is written when a checkpoint is created during restart, when requested by the administrator, or by the CheckpointNode. 
* journal (operation log) is also stored on disk and will be used together with checkpoint to fully recover a namenode.

# Main methods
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
 - Format of a transection
    - the opcode (byte)
    - the transaction id (long)
    - the actual Writables for the transaction
   


