DataNodes send block reports periodically after completing the handshake with the namenode
* sent whenever the datanode has a full block report lease
  * the datanode requests a full block report lease with every heartbeat if at least 6 hours have elapsed since the last block report was sent
* a block report is sent immediately if the storage locations for the datanode are changed
* block reports are sent until shutdown or refreshNamenodes (effectively a restart)
* BPServiceActor.offerService() sends the block reports
* block reports are constructed using BlockReportRequestProto.Builder

The namenode responds to a block report by sending one or more [DatanodeCommands](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/DataNode-Commands) to the datanode
* The BPServiceActor sends these commands to the BPOfferService where they are processed sequentially