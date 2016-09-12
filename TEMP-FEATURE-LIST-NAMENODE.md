NN


IN:
* Checkpointing
* Heartbeats
* Enforcing replication
* Nameystem
* Finding stale and corrupted blocks


OUT:
* Appends (and Truncates)
* Leases
  * If a file is write-once, then Leases are unnecessary 
* HA
* Permissions
* Erasure Encoding


POTENTIAL FEATURES:
* Async Operations
* Tiered Storage. Have a much smarter policy of placing data considering the underlying storage media (SSD vs disk)
* Create a file with a specific size 
   * What if the file needs to be bigger than the specified size? 
   * Preallocate chunks for a file at the beginning, so we will not have to deal with latency during addBlock()
* In memory files (1 of the 3 replicas always in memory). 
   * This is just a subset of caching, so we probably will not have to worry about this
   * Perhaps we could build a form of paging similar to databases that will allow clients to store more "In-Memory files" than the memory limitations of the system
* Cross cluster replication
   * Automatically replicate one HDFS cluster's data to another
* Perhaps optimizing for certain applications
   * Such as using HDFS as a pure archival storage. Low read (possibly write) throughput and extremely low disk utilization.

KINDA FEATURES:
* Immutable paths (no renames, deletes...?)
   * This means we would not need to worry about locking the namesystem 
* Immutable files (write once)
   * Once a file is written to and closed, it is only available for read
     * Is it possible to read a file while its being written to? 

DN:


IN:
* Block reports
* Heartbeats
* Handshake/registration
* Read/write
* Checksums
* Replication/Recovery

OUT:
* Permissions


POTENTIAL FEATURES:
* Cache bypassing + Cox/Rixner paper
* Erasure Coding
* Striping
