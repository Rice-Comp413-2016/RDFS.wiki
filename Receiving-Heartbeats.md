## Overview

DataNodes periodically send Heartbeat messages to the NameNode. The Heartbeat messages indicate that the DataNode is still alive. They also provide several items: 
* a list of StorageReports
* the cache capacity and how much of the cache is being used
*  the current number of transmits
* the number of transceivers (?)
* the number of failed volumes and a description of the failures

A DataNode can also request a full block report lease on itself via Heartbeat. 

The NameNode responds by providing:
* a list of commands for the DataNode to execute
* state of the NameNode (haState)
* rolling upgrade info
* block report lease ID, if requested

## Use cases

A DataNode sends a Heartbeat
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
