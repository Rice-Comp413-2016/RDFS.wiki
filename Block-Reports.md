A DataNode identifies block replicas in its possession to the NameNode by sending a block report. A block report sends the following for each block replica the server hosts:

* block ID
* generation stamp 
* length

The first block report is sent immediately after the DataNode registration. Subsequent block reports are sent every 6 hours by default (or hour according to some articles, but 6 according to our research) and provide the NameNode with an up-to-date view of where block replicas are located on the cluster.

## Block Report Lease

Before data nodes can give their block reports they first have to request a block report lease by sending a [Heartbeat](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/Heartbeats) with the requestBlockReportLease field set
* The leases are managed by the BlockReportLeaseManager
  * It will award leases to data nodes which havent reported the longest first and it has a maximum number leases it can give out at any point in time
    * This limit is in place to not overload the name node with block reports
  * a data node can bypass the controls by sending a block report with a lease id of 0, which is always accepted by the name node

After obtaining the lease, the DataNode sends the block report to the NameNode as as list of StorageBlockReport objects (although to be technical, for sending over the newtork the report is repackaged into a BlockReportRequestProto, which the NameNode converts back to a list of StorageBlockReports).
* The BlockReportProcessingThread handles all block reports
  * it will call processReport() on each report to update the data node storage info
    * this will calculate which blocks are corrupt, need reconstruction, are invalidated or are being constructed
    * it will add the blocks to the corresponding block state lists which will be processed later


## Conditions For Sending
DataNodes send block reports periodically after completing the handshake with the namenode
* sent whenever the datanode has a full block report lease
  * the datanode requests a full block report lease with every heartbeat if at least 6 hours have elapsed since the last block report was sent
* a block report is sent immediately if the storage locations for the DataNode are changed
* block reports are sent until shutdown or refreshNamenodes (effectively a restart)
* BPServiceActor.offerService() sends the block reports
* block reports are constructed using BlockReportRequestProto.Builder

The namenode responds to a block report by sending one or more [DatanodeCommands](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/DataNode-Commands) to the datanode
* The BPServiceActor sends these commands to the BPOfferService where they are processed sequentially