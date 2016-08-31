Question for PETER: Do we also track the replication information within INode?

Question for PETER: The BlockManager and BlockMap are also inherently tied to the INodes. So we will have to work closely with the BlockManager team to make sure we are properly tracking the block -> file and file -> block mappings.  (is this true?)

# Namespace Manager 
## Overview
The namespace manager will handle all the metadata regarding the namespace of the file system. It will basically use a tree of INode's to track the directory structure of the filesystem. Within this directory structure, we will track namespace, access permissions, access times, and disk utilization.

The namespace manager will work closely with the Operation Log to ensure that all its in memory data structures are either persisted to disk or can be recovered in the case of server restarts. 

## Main Classes

INode: Each INode will track attributes like permissions, modification and access times, namespace and disk space quotas. The file system layout is treated like a tree. These INodes are easily serialized to disk. 

FSDirectory: Keeps track of the system's file directory state. It will also keep the file->chunks mapping always up to date and persisted. This is the core component of the NameSpace Manager.

FSImage: A persisted version of the file system state that is used for checkpointing and operation logging for namespace edits. 

FSNamesystem: does the actual bookkeeping work for the DataNodes.
It tracks several important tables. 
1)  valid fsname --> blocklist  (kept on disk, logged)
2)  Set of all valid blocks (inverted #1)
3)  block --> machinelist (kept in memory, rebuilt dynamically from reports)
4)  machine --> blocklist (inverted #2)
5)  LRU cache of updated-heartbeat machines

Not all of these functions necessarily belong to the Namespace Manager, but we must be aware of all the changes and how they are persisted / accessed. 

## Interactions with Operation Log

The namespace information and file->chunk mapping must be durable, which means that we must coordinate with the Operation Log. A set of possible Edits will have to be determined for us to correctly rebuild the metadata on NameNode server restart. 

## Use Cases

## Questions


