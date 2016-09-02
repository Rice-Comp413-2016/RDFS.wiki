# Sending Heartbeats

* DataNodes start sending [heartbeats](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/Heartbeats) as soon as they have completed the handshake with the namenode
* DataNodes send heartbeats every 3 seconds (by default).
* Heartbeats are sent until shutdown or refreshNamenodes (effectively a restart)
* BPServiceActor.offerService() sends the heartbeats
* The heartbeat is constructed using HeartbeatRequestProto.Builder
* The Datanode requests a full block report lease if a block report is due

Upon receiving the HeartbeatResponseProto response from the NameNode, the DataNode:
* creates a HeartbeatResponse using the response from the NameNode
* updates the state of the NameNode (HAServiceState)
* processes the commands sent by the NameNode
  * possible commands are enumerated in DatanodeProtocol.java
  * commands are handled by the BPOfferService