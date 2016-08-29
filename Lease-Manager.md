Lease Manager:

Whenever a client application tries to write data into an existing file, we must check whether another client is currently writing data to the same file. If this is the case, then we reject their write. If this is not the case then we grant the client the right to write, and this grant is called a lease. This client will have the right to write as long as the lease has not expired, or the file was closed (in which case the lease is considered 'expired'). The client must refresh the lease as long as they want it.

Use cases and protocols: 

- Client A writes to some file F
  - The lease for file F is currently given to some Client B
     - Reject Client A's write request
         - Q: Does or can write return false? 
  - The lease for file F is not taken
     - Grant the lease to Client A and allow the write to happen 

- Client A renews its lease on file F
  - Client A did not have a lease on the file in the first place
     - Is this possible, how is it handled? 
  - Client A had a lease, and its timer is now reset

- Client A has a lease on file F and it has been time T since it renewed the lease
  - If T >= to some threshold
     - Revoke the lease client A had for file F
  - If T < some threshold
     - Do nothing 

- Client A has a lease on file F and closes file F
  - Revoke the lease 

- Client A renews its lease
  - All files that Client A has a lease for will have that lease renewed
     - There could be 0 or 1 files 

General protocols and restrictions

- The default time that a lease will expire if not explicitly renewed is 1 minute 




