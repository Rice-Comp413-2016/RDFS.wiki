As a filesystem, HDFS provides the ability to manage its namespace to create, rename, open, close, and delete files.
###What it is
- Create
 - Specify a filename to open, and optionally a block size to use for its construction.
 - Receive address of available datanode that will handle receiving the file data.
 - Fails if the file already exists.
- Rename
 - Specify the old filename and the new filename.
 - Fails if the old name does not exist or the new name is already taken.
- Open
 - Specify a filename.
 - Recieve address of datanode that holds replica of the requested file.
 - Fails if the file does not exist.
- Close
 - End read/write access to a file handler received from create or open.
- Delete
 - Specify filename to delete.
 - Fails if the file does not exist.

###How it's used
The client interface to the operations is defined in the ClientNameNode
protocol, unmodified from Apache HDFS to allow our namenode to serve as a
drop-in replacement for the Apache namenode.

###Why it's important
The functionality described in this page serves as the basic interface for
clients to access and manage the files and folders of the filesystem.

###Performance
Must setup internal datastructures to enable efficient lookup of existence of
filename and the blocks associated to a given filename. Otherwise the
bottleneck is in communication between the client and the NameNode.

###Additional
Each of these operations requires coordination with the operation log to ensure
consistency in case of a crash. Obtaining datanode locations corresponding to
file names requires querying the block manager. The delete action involves the
heartbeat system in that the next heartbeat from each datanode that holds a
replica of the deleted file needs to be responded with a delete command.
