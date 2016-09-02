HDFS employs a "write-once-read-many" model to optimize for throughput. Files in HDFS are write-once and have strictly one writer at a time. Optionally, HDFS (plans to support?) supports append() functionality that allows the client to append data to an existing file. In this section we will first discuss how a client performs that single write and then we will discuss how a client may append to a pre-existing file. 

**Creating a File** 

To write data to HDFS, the client must first create a file. To create a file, the client calls create() on an instance of the  DistributedFileSystem class and provides a pathname. The client must also provide an FsPermission object specifying the write permissions for the file. The DistributedFileSystem object communicates to the NameNode to create a new file. However, the NameNode is not contacted immediately. Rather, the client writes to a temporary local file first, instead of the FSDataOutputStream.  When the written data accumulated exceeds 1 HDFS block size (typically 64MB, although the client can provide a different block size in the call to create()), a DataStreamer asks the NameNode to insert the filename into the hierarchy and allocates a data block for it. Then, the client flushes the local block to the specified data block using the FSDataOutputStream. As more data is written to the FSDataOutputStream, the NameNode will allocate more blocks for the file. When the client has completed the write, it calls close() on the FSDataOutputStream.

**[Still researching/In progress]: Append Writes**

To write data in the form of an append() to an existing file, the client calls append() on an instance of the DistributedFileSystem class and provides a pathname. The call contacts the NameNode to verify that the file exists and for the block locations (addresses of the DataNodes that contain copies of the blocks allocated to the file). If the file exists, the call returns an FSDataOutputStream for the client to write the data to append to. 
 As more data is written to the FSDataOutputStream, the NameNode will allocate more blocks for the file.

When the client has completed the write, it calls close() on the FSDataOutputStream.

Reference material: 
http://data-flair.training/blogs/hadoop-hdfs-data-read-and-write-operations/
https://hadoop.apache.org/docs/r1.2.1/hdfs_design.html
http://itm-vm.shidler.hawaii.edu/HDFS/ArchDocCommunication.html