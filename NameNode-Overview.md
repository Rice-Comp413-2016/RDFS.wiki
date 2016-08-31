# NameNode Overview

The NameNode is the central hub for a HDFS cluster. It keeps track of the directory tree structure, chunk locations, and a mapping of files to their chunks. It does not store the actual chunks. There are usually one or two NameNodes and many DataNodes per cluster. Consequently, the NameNode is considered to be a single-point-of-failure in HDFS. 

Client applications talk to the NameNode whenever they want to read, write, copy, delete, or move a file. The NameNode responds with a list of DataNodes, and then the client application talks directly to the DataNodes. This reduces the amount of traffic that flows through the NameNode. 

When the HDFS system starts up, 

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
           

