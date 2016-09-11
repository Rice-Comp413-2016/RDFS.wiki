Clients can make DataNodes cache specific files or directories. This is very useful if the client knows that certain items will be frequently accessed. In HDFS, caching is "centralized" in the NameNode. The NameNode receives the request for caching, and the NameNode delegates caching commands to DataNodes. 

## Relevant classes
* CacheDirective: a path to a file or directory to be cached. Caching directories is not recursive--only files in the directory will be cached. 
* CachePool: A set of CacheDirectives that share the same permissions. 

## Use cases

Client issues a CacheDirective
* The client adds a CacheDirective to the NameNode, which is then stored in a list by the CacheManager
* A CacheReplicationMonitor periodically checks the CacheManager’s list of CacheDirectives
  * Counts how many CachePools contain each block
  * Adds over-replicated blocks to the respective DataNodeDescriptor’s pendingUncached list
  * Adds under-replicated blocks to the respective DataNodeDescriptor’s pendingCached list
* The DatanodeManager sends the pendingUncached and pendingCached lists as part of the HeartbeatResponse

Client removes a CacheDirective
Similar to the case of adding a CacheDirective, the CacheManager removes the CacheDirective from the list and issues commands to uncache the relevant blocks. 

## Resources
* https://hadoop.apache.org/docs/r2.7.2/hadoop-project-dist/hadoop-hdfs/CentralizedCacheManagement.html#Cache_directive
