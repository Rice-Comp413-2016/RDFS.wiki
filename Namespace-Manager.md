# Namespace Manager 
## Overview
The namespace manager will handle all the metadata regarding the namespace of the file system. It will basically use a tree of INode's to track the layout of the file system. 

The namespace manager will work closely with the Operation Log to ensure that all its in memory data structures are either persisted to disk or can be recovered in the case of server restarts. 

The BlockManager and BlockMap are also inherently tied to the INodes. So we will have to work closely with the BlockManager team to make sure we are properly tracking the block -> file and file -> block mappings. 

## Main Classes

INode: Each INode will track attributes like permissions, modification and access times, namespace and disk space quotas. The file system layout is treated like a tree. These INodes are easily serialized to disk. 

FSDirectory: Keeps track of the system's file directory state. It will also keep the file->chunks mapping always up to date and persisted.

FSImage: A persisted version of the file system state that is used for checkpointing and operation logging for namespace edits. 

## Interactions with Operation Log

The namespace information and file->chunk mapping must be durable, which means that we must coordinate with the Operation Log. A set of possible Edits will have to be determined for us to correctly rebuild the metadata on NameNode server restart. 

## Use Cases

## Questions


