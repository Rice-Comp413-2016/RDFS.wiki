Checksums are used to verify the integrity of data in HDFS.
## Usage
Checksums are created by the client when they create a file.  The DataNode stores the checksum in the metadata block.

[WIP: How checksums are updated during appends]

Occasionally, the DataNode runs a scanner that recomputes the checksums and makes a log of scanner runtime.  If the stored checksum doesn't match the computed, the DataNode notifies the NameNode that this copy is corrupt.

When a client wants to read a data block, the relevant DataNode will return the checksum as well.  The client uses it to verify that the data is still correct.  If it is not, the client alerts the NameServer that this copy is corrupt.