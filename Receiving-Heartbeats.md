## Use cases

A DataNode sends a [Heartbeat](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/Heartbeats)
* NameNodeRpcServer receives the Heartbeat
 * FSNamesystem handles the Heartbeat
   * DatanodeManager builds a list of commands to be executed by the DataNode
     * possible commands
       * if the DataNode is unregistered, a register command
        * replicate a list of blocks
        * reconstruct a list of blocks
        * invalidate a list of blocks
        * set the bandwidth for rebalancing
   * HeartbeatManager stores the Heartbeat with its DataNode
   * a block report lease ID is generated, if requested
   * haState is created

A DataNode fails to send a Heartbeat
* HeartbeatManager has a monitor thread that checks Heartbeats every 5s
* the monitor thread:
 * counts the number of stale Datanodes and storages
 * removes dead DataNodes from the DatanodeManager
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