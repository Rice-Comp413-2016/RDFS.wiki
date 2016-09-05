DataNodes periodically send Heartbeat messages to the NameNode. The Heartbeat messages indicate that the DataNode is still alive. 

Please refer to datanode Heartbeat wiki for detailed info about Heartbeat messages. (As John's suggested, we want to reduce duplicates so everything will be up-to-date)

**Datanode Heartbeat** : [Heartbeats](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/Heartbeats)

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

A DataNode sends a [Heartbeat](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/Heartbeats)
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

## Questions

## Comments
* How often does a DataNode need to send a Heartbeat
 * 5s!
* Are heartbeats only expected once we are out of safemode
 * no, they can be received during safemode
* Does the heartbeat manager initiate replication if a datanode died?
 * Not really the HeartbeatManager. It's a command from the DataNodeManager. 
* (Joe's comment): 'A DataNode can also request a full block report lease on itself via Heartbeat.' Is sending heartbeat message the only way to request a lease?
