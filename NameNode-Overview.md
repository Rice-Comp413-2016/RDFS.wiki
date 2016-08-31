# NameNode Overview

This document lays out the basic functionalities and components of the NameNode. The NameNode's primary function is to record and provide an access point (for clients and DataNodes) to the following mappings:

1. The namespace / state of the directories
2. File -> chunk mapping
3. Chunk -> Datanode mapping

The NameNode is also in charge of...
The core components of the NameNode are:
## BlockManager
## Checkpointing and Snapshots
## Heartbeats
## Leases
## Namespace Manager
Tracks the directory state of the file system (permissions, namespaces, disk utilization, and access times) using a tree of INodes. This accounts for:

1. The namespace / state of the directories
2. File -> chunk mapping

Is persisted by the Operation Log and Checkpointing. Also handles concurrent-safe modifications of the namespace. Also works with the ChunkManager to maintain and store:

3. Chunk -> Datanode mapping (is this true?)

## Operation Log
## Startup Manager
## NameNode Metrics
           


