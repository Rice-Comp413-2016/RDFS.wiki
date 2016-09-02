# RegisterCommand

A RegisterCommand is an instruction to a DataNode to register with the NameNode. This command can't be combined with other commands in the same response. This is because after the DatNode processes RegisterCommand, it will skip the rest of the [DataNodeCommands](https://github.com/Rice-Comp413-2016/Rice-HDFS/wiki/DataNode-Commands) in the same HeartbeatResponse.