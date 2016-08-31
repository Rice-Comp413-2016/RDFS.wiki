# Several key concepts
* inodes: Namenode internal structure that record attributes like permissions, modification and access times, namespace and disk space quotas.
  - are inodes on a per file basis? PETER: yes, one INode per file and folder
* image: inodes and the list of blocks that define the metadata of the name system. (kept in RAM).
* checkpoint: The persistent record of the image stored in the NameNode's local native filesystem. 
* journal: a write-ahead log that records changes to HDFS.

**Difference between checkpoint and Journal:** 
* checkpoint is stored on disk and will **not** be changed by the NameNode; a new file is written when a checkpoint is created during restart, when requested by the administrator, or by the CheckpointNode. 
* journal (operation log) is also stored on disk and will be used together with checkpoint to fully recover a namenode.

# Main Classes
##At a high level: FSEditLog uses JournalManager to manage several journals, and writes all transactions to disk using EditLogOutputStream.##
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
 ##This class is pretty long and I'm still understanding how each method works##
 - Main class that maintains a log of the namespace modifications
 - State machine designs 
   - Uninitialized state at first
   - In_segment (ready to be written)
   - Between_Log_SEGMENT (no written allowed)
 - editsDirs
   - The edit directories that are shared between primary and secondary.
   - each journal is responsible for one directory
 - supports synchronization

# Questions:
- How does FSEditLog interact with namenode? 
- How are operations added to the journal?  

- Operations


   


