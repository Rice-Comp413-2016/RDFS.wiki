Lease Manager:

Whenever a client application tries to write data into an existing file, we must check whether an other client is currently writing data to the same file. If another client has the lease, then we reject their write. 