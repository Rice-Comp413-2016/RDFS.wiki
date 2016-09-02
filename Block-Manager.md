# Block Manager 
I still need to do more research on the different functions in the BlockManager.java class
## Overview
The Block Manager controls block placement and replication in the cluster, retrieving lists of blocks from the datanodes, and fault tolerance code to get rid of corrupted blocks and restore the cluster if there is a failure. It also records stats about storage info.
To handle all these tasks asynchronously, there are different daemons for each of the different tasks that are created at startup. There are locks on each blocks to synchronize threads accessing the same blocks and it seems like each thread is persistent.
## Main Data Structures
* BlockInfo
 * This Class holds information on each individual block
 * It holds the id of its block collection and a list of DataNodeStorageInfo objects
 * There are two different types of Blocks
   * Contiguous Block
     * This a normal block that represents a file chunk
    * Striped Block
      * This is a collection of blocks that is used for storing chunks of erasure coding files
* Block Collection
  * A list of a file's BlockInfo objects
  * Used to get last Block of a file efficiently and to determine if the file is under Construction
* BlockMap
  * A mapping of a BlockInfo to its corresponding block collection and DataStorageInfo objects
* DataNodeDescriptor
  * Main communication interface between the namenode and the datanodes
  * Stores all relevant information of a single data node
    * Network info so that the namenode can send data to the data nodes
    * Lists of blocks that either need to be replicated, erasure coded, recovered, and invalidated in next cycle
    * Storage info of blocks on the data node
    * A cache of blocks which speeds up lookups
* DataNodeStorageInfo
  * Main class for storage info in a datanode
  * A datanode can have multiple storage info objects at a time
  * What it stores:
    * Storage type for all its blocks
    * Stats used in making storage reports
    * Blocks that are scheduled for storage in this location
    * Blocks that are stored in TreeSet for fast lookups
* BlockPlacementPolicy
  * class for calculating placement of block and its replicas based on the specific policy
  * 4 different policies:
    * Default- This is just places original in different rack and the replicas on different nodes on same rack
       * Node Group- refines default to ensure two blocks are on different node groups of same rack
       * Upgrade Domain- refines default to ensure all three blocks have unique upgrade domains
    * Rack Fault Tolerant- places all blocks on different racks
  * public DatanodeStorageInfo[] chooseTarget() does the calculations

## Block States
* A block can be marked one of many states
  * Under Construction- a new block has been made but has not been replicated enough times yet
  * Corrupted- a block that has been written to but the timestamps on the block and its BlockInfo object do not match up
    * a block and all its replicas must have this problem to be considered corrupt
  * Stale- a block whose datanodes havent sent a recent block report
  * Invalid- a block that is set to be deleted by the namenode
  * Reconstruction- an under replicated block that is set to be restored to standard replication factor
* Each of these states has a corresponding block class associated with it


##Block Reports
Before data nodes can give their block reports they first have to request a block report lease by sending a heartbeat with the requestBlockReportLease field set
* The leases are managed by the BlockReportLeaseManager
  * It will award leases to data nodes which havent reported the longest first and it has a maximum number leases it can give out at any point in time
    * This limit is in place to not overload the name node with block reports
  * a data node can bypass the controls by sending a block report with a lease id of 0, which is always accepted by the name node

After obtaining the lease, the data node sends the block report to the name node as a BlockListAsLong object.
* The BlockReportProcessingThread handles all block reports
  * it will call processReport() on each report to update the data node storage info
    * this will calculate which blocks are corrupt, need reconstruction, are invalidated or are being constructed
    * it will add the blocks to the corresponding block state lists which will be processed later

## Replication
private class ReplicationMonitor
* This thread maintains that each block meets at least the minimum replication factor, if not it will add a replication job on the queue and handle when it is popped off. it is mostly managed with the Replication monitor, which periodically checks the replication factor of blocks.

public BlocksWithLocations getBlocksWithLocations
* it gets blocks and their locations with this method mostly, where it polls each datanode with a request to send their block list. Then it calculates the replication factor of each block and sees if any are under replicated

int computeDatanodeWork()  
private void processPendingReconstructions() 
void rescanPostponedMisreplicatedBlocks() 
* these methods compute the replication work for the data nodes and then add the work to their queues stored in their DataNodeDescriptor. 
* They are periodically called by the monitor

## Corrupted Blocks 
private BlockToMarkCorrupt checkReplicaCorrupt 
* This verifies if a specific block is corrupt or is under construction, corrupted blocks are then removed when the data nodes process their block work for the cycle.

## Storage Fragmentation Handler
private class StorageInfoDefragmenter
* this class compacts Block TreeSet that do not meet the minimum fill factor
  * The tree is in DataNodeStorageInfo
  * It compacts it by remaking the tree
* it runs in a separate thread 


## Comments
* How does the block manager interact with the DataNodes...it seems like there is a field datanodeManager, which I am guessing is used to poll each datanode? 
  * It also seems there is a bunch more interaction that you should probably talk to NameNode people about 
* Look into completing/committing blocks and what that entails
  * Probably should document the different statuses that a block can have (Under Construction/Complete/etc) 
* What is a LocatedBlock? (It seems like this will be a shared data structure amongst different groups and it seems like the BlockManager often creates it)
* How do we know whether a block is corrupt? 
* What is block reconstruction? 
