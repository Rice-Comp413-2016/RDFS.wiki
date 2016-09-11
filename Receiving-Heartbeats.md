DataNodes periodically send [Heartbeat](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/Heartbeats) messages to the NameNode. The Heartbeat messages indicate that the DataNode is still alive and provide high-level statistics about the DataNode. 

## Relevant classes and data structures
DatanodeDescriptor: describes a DataNode; only exposed to the NameNode
* replicateBlocks, a queue of Block and DatanodeStorageInfo array pairs describing which blocks to replicate on which Storages

DatanodeManager
* datanodeMap, a mapping of DataNode UUIDs to DatanodeDescriptors

HeartbeatManager
* datanodes, a subset of the DatanodeDescriptors in DatanodeManager's datanodeMap
* DatanodeStats stats, combined statistics about the DataNodes 

Blockmanager
* holds references to the DatanodeManager and the HeartbeatManager

## Use cases

A DataNode sends a Heartbeat
* NameNodeRpcServer receives the Heartbeat
 * FSNamesystem handles the Heartbeat
   * BlockManager reports how many transmissions are available for this DataNode
   * DatanodeManager builds a list of commands to be executed by the DataNode
       * if the DataNode is not in datanodeMap, then only a register command is sent
        * replicate a list of blocks, limited by number of available transmissions k 
         * the list of blocks to replicate is the first k elements of DatanodeDescriptor's replicateBlocks
        * reconstruct a list of blocks
        * invalidate a list of blocks
        * set the bandwidth for rebalancing
   * HeartbeatManager stores the Heartbeat with the DatanodeDescriptor
   * a block report lease ID is generated, if requested
   * haState is created

A DataNode fails to send a Heartbeat
* HeartbeatManager has a monitor thread that checks Heartbeats every 5s
* the monitor thread:
 * counts the number of stale DataNodes and storages and stores the counts in DatanodeManager
 * removes dead DataNodes from the DatanodeManager's datanodeMap and HeartbeatManager's datanodes
   * a DataNode is dead if a Heartbeat hasn't been received for heartbeatExpireInterval
 * if a storage failed, removes blocks associated with the storage from BlockManager
