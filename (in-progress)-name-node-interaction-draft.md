Name and data node interaction

Authors: Peter, Nich, Abhishek

Namespace manager:

https://issues.apache.org/jira/browse/HADOOP-1687
- Filename -> block sequence 
- Must be persisted
- Block -> machine list
- Created at startup

BlockManager

https://issues.apache.org/jira/browse/HADOOP-1652
- Manages blocks (locations)    
- Handles bad blocks as reported by client 
- Also handles replication
- Block-placement policy

HeartbeatManager

- Maintains a list of “alive” DataNodes and periodically removes outdated ones
- Maintains statistics
- Decommissions dead DataNodes
- Separate monitor thread that checks for heartbeat updates

