Startup Manager 

http://hortonworks.com/blog/understanding-namenode-startup-operations-in-hdfs/
    Read file system metadata from the fsimage file.
    Read edit logs and apply logged operations to the file system metadata.
    Write a new checkpoint (a new fsimage consisting of the prior fsimage plus the application of all operations from the edit logs).
    Remain in safe mode until a sufficient number of blocks have been reported by datanodes.
