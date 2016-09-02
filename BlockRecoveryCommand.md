# BlockRecoveryCommand

BlockRecoveryCommand is an instruction to a data-node to recover the specified blocks. The data-node that receives this command treats itself as a primary data-node in the recover process. Block recovery is identified by an ID that is also the new generation stamp, which the block will have after the recovery succeeds.

This command just requires a list of blocks with their corresponding new generation stamps.