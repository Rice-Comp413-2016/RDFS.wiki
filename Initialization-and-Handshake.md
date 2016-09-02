After initialization, BPServiceActor.connectToNNAndHandshake is called.
* This first calls DataNode.connectToNN and gets back a DatanodeProtocolClientSideTranslatorPB that is used for communication with the NameNode
* Then there is the handshake with the NameNode, consisting of 2 phases:
  * a loop calls DatanodeProtocolClientSideTranslatorPB.versionRequest() every 5 seconds until the NameNode returns a NamespaceInfo object
    * NamespaceInfo contains information about the capabilities supported by the NameNode and some version number information
    * The DataNode checks that the software version number returned by in the NamespaceInfo is at least as high as the minimum version number that the DataNode is configured for
    * The NamespaceInfo is stored by the BPServiceActor and BPOfferService.initBlockPool() is called if this is the first block pool to connect to the NameNode
  * BPServiceActor.register() is called to register the block pool with the NameNode
    * DatanodeProtocolClientSideTranslatorPB.registerDatanode() is called, passing a DatanodeRegistration object to the NameNode
    * DatanodeRegistration contains information about which storage the DataNode is serving
    * The DataNode receives a DatanodeRegistration object in response and stores it in the BPServiceActor
    * The response contains a registrationID for the DataNode