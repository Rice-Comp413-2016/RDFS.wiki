DataNodes periodically send Heartbeat messages to the NameNode. The Heartbeat messages indicate that the DataNode is still alive. They also provide several items: 
* DataNodeRegistration, an object that contains all the information the NameNode needs to identify and verify a DataNode when it contacts the NameNode
* a list of StorageReports
* the cache capacity and how much of the cache is being used
*  the current number of transmits
* the number of transceivers (?)
* the number of failed volumes and a description of the failures

A DataNode can also request a full block report lease on itself via Heartbeat. 

The NameNode responds to heartbeat messages by providing:
* a list of [commands](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/DataNode-Commands) for the DataNode to execute
* state of the NameNode (haState)
* rolling upgrade info
* block report lease ID, if requested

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

*(Joe's comment): 'A DataNode can also request a full block report lease on itself via Heartbeat.' Is sending heartbeat message the only way to request a lease?
