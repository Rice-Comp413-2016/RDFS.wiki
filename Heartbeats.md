DataNodes periodically send Heartbeat messages to the NameNode. The Heartbeat messages indicate that the DataNode is still alive. They also provide several items: 
* DataNodeRegistration, an object that contains all the information the NameNode needs to identify and verify a DataNode when it contacts the NameNode
* a list of StorageReports
* the cache capacity and how much of the cache is being used
*  the current number of transmits
* the number of transceivers (?)
* the number of failed volumes and a description of the failures

A DataNode can also request a full block report lease on itself via Heartbeat. 

The NameNode responds to heartbeat messages by providing:
* a list of [commands](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/DataNode-Commands) for the DataNode to execute
* state of the NameNode (haState)
* rolling upgrade info
* block report lease ID, if requested