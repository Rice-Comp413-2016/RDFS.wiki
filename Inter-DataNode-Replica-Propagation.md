# Inter-DataNode Communication
DataNodes communicate using the InterDatanodeProtocol interface, which they implement. Through this interface, DataNodes can initialize and update replicas by interacting with ReplicaRecoveryInfo objects.

### Inter-Datanode Communication Protocol
DataNodes communicate for replication initialization and updating purposes using an interface called InterDatanodeProtocol. The DataNode object itself is an InterDatanodeProtocol by virtue of implementing the interface.

### File System Data Service
The inter-DataNode interface functionality is performed mainly by FsDatasetSpi objects, which are file system data set service provider interface objects. These FsDatasetSpi objects interact more closely with the native file system.

### Replica Information Objects
ReplicaRecoveryInfo objects have a block, by virtue of extending the abstract object Block. They contain information about the replica state, the block ID, the length of the disk, and other statistical data about the block and replica.

The implementation for the FsDatasetSpi interface performs update replication recovery as follows. The replica information (ReplicaRecoveryInfo) is retrieved from mapping of volumes. Multiple checks are performed to ensure the state of the replica is correct. The replica length is updated and the blocks are copied.

The implementation for the FsDatasetSpi interface performs initialization of replica recovery (ReplicaRecoveryInfo) as follows. Any writers to the replica are stopped. The state of the replica is checked for correctness. Finally, the initialized ReplicaRecoveryInfo object is returned.

### Transferring Replica Blocks
In the DataNode object, there exists a method called transferReplicaForPipelineRecovery. These method takes as input the block to transfer, an array of DataNode information objects -- called targets -- (telling the DataNode which DataNodes to target for the transfer), an array of storage types for the targets, and the client name.

## In Code
### Inter-Datanode Protocol (IDNP) Classes

* [**IDNP Interface**](https://github.com/srdieffenbach/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/protocol/InterDatanodeProtocol.java)

* [**File System Dataset Service Provider Interface** (does work of IDNP for DataNode Class)](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/datanode/fsdataset/FsDatasetSpi.java)

* [**File System Dataset Service Provider Implementation**](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/datanode/fsdataset/impl/FsDatasetImpl.java)

* [BPOfferService](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/datanode/BPOfferService.java)

* [Description of how to add protocols](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/protocolPB/overview.html)

* [IDNP Protocol Buffer](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/protocolPB/InterDatanodeProtocolPB.java)

* [IDNP Server-side Translator Protocol Buffer](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/protocolPB/InterDatanodeProtocolServerSideTranslatorPB.java)

* [IDNP Translator Protocol Buffer](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/protocolPB/InterDatanodeProtocolTranslatorPB.java)

### Replication Classes

* [**Replica Interface**](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/datanode/Replica.java)

* [**Replica Recovery Information Structure**](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/protocol/ReplicaRecoveryInfo.java)

* [Replica Handler](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/datanode/ReplicaHandler.java)

* [Replication Info Object](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/datanode/ReplicaInfo.java)

* [Replication Under Recovery Object](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/datanode/ReplicaUnderRecovery.java) 

* [Replication Waiting to be Recovered Object](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/datanode/ReplicaWaitingToBeRecovered.java)

* [Replication in Pipeline Interface](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/datanode/ReplicaInPipelineInterface.java) 

* [Replication in Pipeline Object](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/datanode/ReplicaInPipeline.java)

* [Replication Being Written Object](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/datanode/ReplicaBeingWritten.java)

* [Replication Already Exists Exception](https://github.com/apache/hadoop/blob/trunk/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/datanode/ReplicaAlreadyExistsException.java)