# Block Manager 
I still need to do more research on the different functions in the BlockManager.java class
## Overview
The Block Manager controls block placement and replication in the cluster, retrieving lists of blocks from the datanodes, and fault tolerance code to get rid of corrupted blocks and restore the cluster if there is a failure. It also records stats about storage info.
To handle all these tasks asynchronously, there are different daemons for each of the different tasks that are created at startup. There are locks on each blocks to synchronize threads accessing the same blocks and it seems like each thread is persistent.
## Replication Thread
private class ReplicationMonitor
* This thread maintains that each block meets at least the minimum replication factor, if not it will add a replication job on the queue and handle when it is popped off. it is mostly managed with the Replication monitor, which periodically checks the replication factor of blocks.

public BlocksWithLocations getBlocksWithLocations
* it gets blocks and their locations with this method mostly, where it polls each datanode with a request to send their block list. Then it calculates the replication factor of each block and sees if any are under replicated

## Corrupted Blocks
private BlockToMarkCorrupt checkReplicaCorrupt
This verifies if a specific block is corrupt or is under construction, corrupted blocks are then removed when the job is popped off by the thread.
