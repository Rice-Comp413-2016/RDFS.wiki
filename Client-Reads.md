In order for a client to read a file from HDFS, the client first contacts the NameNode by calling open() on an instance of the  DistributedFileSystem class. The DistributedFileSystem object talks to the NameNode through a DFSClient object to determine the location of the blocks of the file. The NameNode then returns a FSDataInputStream object which has stored the addresses of all the DataNodes that manage a copy of the first few blocks (the number of which is specified by the prefetch size from the DfsClientConfig) of the file. The client interacts directly with the aforementioned DataNodes using the FSDataInputStream to complete the read. 

The client then calls read() on the FSDataInputStream which connects to closest DataNode for the first block in the file. The data is streamed from the DataNode directly back to the client.  

If the end of the block is read, the FSDataInputStream will call on the NameNode for the closest DataNode containing the next block of the file and continue to stream data back directly to the client as explained previously. 




Reference material: 
http://data-flair.training/blogs/hadoop-hdfs-data-read-and-write-operations/
https://hadoop.apache.org/docs/r1.2.1/hdfs_design.html
http://itm-vm.shidler.hawaii.edu/HDFS/ArchDocCommunication.html