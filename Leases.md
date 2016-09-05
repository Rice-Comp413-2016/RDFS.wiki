## Overview

Whenever a client application tries to write data into an existing file, we must check whether another client is currently writing data to the same file. We do this by managing leases: a lease is a temporary permission to a client to modify a given a file. The NameNode grants leases to clients who request them for a particular file: this client will have the right to write as long as the lease has not expired, or the file was closed (in which case the lease is considered 'expired'). The client must refresh the lease as long as they want to continue modifying the file. Clients can also take leases from other clients if the lease has hit its soft-expiration limit, this process is explained in more detail below.

Leases are managed by FSNamesystem.java and LeaseManager.java. The separate thread that periodically examines the leases and determines which have expired is created during NameNode initiation in the FSNamesystem.java method activate(). Leases are kept in a TreeMap data structure that enables the mapping of path names to leases and clients to leases. DFSClient.java must be the one to renew its lease periodically. 

## Data structures and methods:
- FSNamesystem owns a LeaseManager
- Methods for client to deal with leases
  - renewLease(holder) : refresh the lease (should be done every minute as long as they want to use them) for 'holder'
  - recoverLease(holder, path) : get a lease for the file at 'path' for the client 'holder' 
- Methods provided by FSNamesystem.java (which are mirrored in the LeaseManager) 
  - renewLease(holder) : refresh the lease (should be done every minute as long as they want to use them) for 'holder'
  - recoverLease(holder, path, clientMachine) : get a lease for the file at 'path' for the client 'holder' for the client machine 
- LeaseManager.java
  - addLease(holder, src) : same thing as recoverLease
  - removeLease(inodeId) : removes the lease for the file pointed to by inodeId
  - removeLease(holder, INodeFile) : same as above but with holder and src file
  - reassignLease(Lease, InodeFile, newHolder) : give the lease for InodeFile to the newHolder
  - renewLease(holder) : renew all leases held by holder  
  - leases are held as a map from inodeid to lease, or path to lease, and as a priority queue sorted by expiring leases
  - owns the thread which periodically checks for expired leases 
- methods provided by Lease.java (pretty much only touched by LeaseManager)
 - renew()
 - expiredHardLimit()
 - expiredSoftLimit()
 - getPath()
 - getHolder()
 - changeLease(src, dest) : change the path of the lease 

## Use cases and protocols: 

Note: whoever handles writes and closing of files must interact with the lease manager (see below for outlines of those interactions)  

- Client A deletes/renames file F
   - Revoke all current leases associated with that file/directory 

- Client A creates a file F
  - The lease for file F is given to Client A 

- Client A writes to some file F
  - The lease for file F is currently given to some Client B
     - Reject Client A's write request
         - Q: Does or can write return false? 
  - The lease for file F is not taken
     - Grant the lease to Client A and allow the write to happen 

- Client A has a lease on file F and it has been time T since it renewed the lease (periodic checking of leases done by the namenode discovers that its been time T) 
  - If T >= to some hard threshold
     - Revoke the lease client A had for file F and close file F (or all files that were leased by A)
  - If T >= to some soft threshold
     - Allow the lease to be taken, but leave the file open 
  - If T < some soft threshold
     - Do nothing 

- Client A closes file F
  - The lease is revoked
     - Who handles this, who sees that a file F is closed, they must be responsible for saying leaseManager.removeLease(holder, path)

- Client A renews its leases
  - All files that Client A has a lease for will have that lease renewed (its timer will be reset)
     - There could be 0 or n files -- all files leases' will be renewed 

- AddBlock() is called
  - The lease is automatically renewed 

- At startup 

## General protocols and restrictions

- The default time that a lease will takeable if not explicitly renewed is 1 minute 
- The default time that a lease will expire and the file will be closed is 1 hour 
- Every 2 seconds, some thread will check all leases to see whether any of their thresholds have expired 

## Lease Recovery and interactions with other modules

- How does the lease manager and recovering a lease interact with the block manager and recovering a block? (see link below for some info) 

## Other:
The lease manager has to recover leases for a file F when the hard limit expires or when another client tries to take over the lease from the current owner who's soft limit has expired.

- Algorithm to recover a lease for a file F ( http://blog.cloudera.com/blog/2015/02/understanding-hdfs-recovery-processes-part-1/)
  - Get the DataNodes which contain the last block of f.
  - Assign one of the DataNodes as the primary DataNode p.
  - p obtains a new generation stamp from the NameNode.
  - p gets the block info from each DataNode.
  - p computes the minimum block length.
  - p updates the DataNodes, which have a valid generation  stamp, with the new generation stamp and the minimum     block length.
  - p acknowledges the NameNode the update results.
  - NameNode updates the BlockInfo.
NameNode remove f’s lease (other writer can now obtain the lease for writing to f).
NameNode commit changes to edit log.

## Question
- How does the lease manager interact with the DataNode
 - Can a DataNode request a lease, or does a client have to request a lease. 
 - JOSEPH: Why would data node ever need a lease?



