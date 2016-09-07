##Overview##
Checksums are used to verify the integrity of data in HDFS.

##Use Cases##

###File Creation###
Checksums are created by the client when they create a file. The DataNode stores the checksum in the metadata block.

###Appends###
To do

###Reads###
When a client wants to read a data block, the relevant DataNode will return the checksum as well.  The client uses it to verify that the data is still correct.  If it is not, the client alerts the NameNode that this copy is corrupt.

###Scanning###
Occasionally, the DataNode runs a scanner that recomputes the checksums and makes a log of scanner runtime.  If the stored checksum doesn't match the computed, the DataNode notifies the NameNode that this copy is corrupt.

##Main Data Structures/Relevant Classes##
Checksums are included in the block sent to the client through the use of a [DataTransferProtocol](https://github.com/apache/hadoop/blob/d5f5a6475b19a52bf54f97cd8843408265b888f0/hadoop-hdfs-project/hadoop-hdfs-client/src/main/java/org/apache/hadoop/hdfs/protocol/datatransfer/DataTransferProtocol.java) object's writeBlock method.  The checksum is represented as a [DataChecksum] (https://github.com/apache/hadoop/blob/d5f5a6475b19a52bf54f97cd8843408265b888f0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/util/DataChecksum.java) object.  In addition to holding a checksum, this object includes convenience methods such as one to verify a block has the correct checksum.  Apache's implementation uses the java.util.zip.Checksum as the object that actually calculates the checksum.