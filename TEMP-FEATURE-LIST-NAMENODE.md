NN


IN:
* Checkpointing
* Heartbeats
* Enforcing replication
* Nameystem
* Finding stale and corrupted blocks


OUT:
* Appends (and Truncates)
  * Once a file is written to and closed, it is only available for read
     * Is it possible to read a file while its being written to? 
* Leases
  * If a file is write-once, then Leases are unnecessary 
* HA
* Permissions
* Erasure Encoding


POTENTIAL FEATURES:
* Async Operations
* Tiered Storage (wtf is this)
* Create a file with a specific size 
   * What if the file needs to be bigger than the specified size? 
* In memory files (1 of the 3 replicas always in memory)


KINDA FEATURES:
* Immutable paths (no renames, deletes...?)
* Immutable files (write once)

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
