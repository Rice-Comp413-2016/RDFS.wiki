Lease Manager:

Whenever a client application tries to write data into an existing file, we must check whether another client is currently writing data to the same file. If this is the case, then we reject their write. If this is not the case then we grant the client the right to write, and this grant is called a lease. This client will have the right to write as long as the lease has not expired, or the file was closed (in which case the lease is considered 'expired'). The client must refresh the lease as long as they want it.

- Client A writes to some file, F
  - The lease for file F is currently given to some Client B
     - Reject Client A's write request
         - Q: Does or can write return false? 
  - The lease for file F is not taken
     - Grant the lease to Client A and allow the write to happen 

