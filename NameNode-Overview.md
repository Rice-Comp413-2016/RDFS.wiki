# NameNode Overview

This document lays out the basic functionalities and components of the NameNode. The NameNode's primary function is to record and provide an access point (for clients and DataNodes) to the following mappings:

1. The namespace / state of the directories
2. File -> chunk mapping
3. Chunk -> Datanode mapping

The NameNode is also in charge of...
The core components of the NameNode are:
## BlockManager
## Checkpointing and Snapshots
The NameNode is responsible for storing the HDFS namespace, including the directory tree, file permissions, and the mapping of files to block IDs. It’s important that this metadata (and all changes to it) are safely persisted to stable storage for fault tolerance.

## Heartbeats
## Leases
## Namespace Manager
Tracks the directory state of the file system (permissions, namespaces, disk utilization, and access times) using a tree of INodes. This accounts for:

1. The namespace / state of the directories
2. File -> chunk mapping

Is persisted by the Operation Log and Checkpointing. Also handles concurrent-safe modifications of the namespace.

## Operation Log
## Startup Manager
## NameNode Metrics
           

