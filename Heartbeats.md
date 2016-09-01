DataNodes periodically send Heartbeat messages to the NameNode. The Heartbeat messages indicate that the DataNode is still alive. They also provide several items: 
* a list of StorageReports
* the cache capacity and how much of the cache is being used
*  the current number of transmits
* the number of transceivers (?)
* the number of failed volumes and a description of the failures

A DataNode can also request a full block report lease on itself via Heartbeat. 