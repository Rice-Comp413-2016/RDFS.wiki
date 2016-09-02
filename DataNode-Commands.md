# DataNode Commands

The NameNode responds to heartbeats from the DataNode with, among other things, a list of commands to be executed. (See [Heartbeats](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/Heartbeats).)

The following commands may be sent:

1. [RegisterCommand](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/RegisterCommand)
2. [BlockCommand](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/BlockCommand)
3. [BlockECReconstructionCommand](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/BlockECReconstructionCommand)
4. [BlockCachingCommand](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/BlockCachingCommand)
5. [BlockRecoveryCommand](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/BlockRecoveryCommand)
6. FinalizerCommand (documentation lacking, but has something to do with finalizing a previous upgrade)
7. KeyUpdateCommand (documentation lacking, but has something to do with updating an access key)