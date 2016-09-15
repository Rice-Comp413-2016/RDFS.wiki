* What is is it/What does it do
   * Leases allow for a file to be automatically closed if the writing client fails to close it within a specified time.

* How is it used
   * Client's must renew their lease while they are still writing to a file. 
   * If an hour has passed and the client has neither renewed their lease nor closed the file, then the system will close the file on behalf of the client

* Why does it matter
   * It handles the case for when a client dies before closing the files it was writing to, allowing the system to recover/commit any outstanding blocks

* How it works
   * A lease is created by the NameNode for a file F upon creation of the file 
   * Once the file is closed, the lease dies
   * A client must renew its leases while its still writing to files 
   * If the system detects that a file lease's time has exceeded an hour, then the file is forcibly closed

* Performance concerns
   * This is an extremely lightweight manager. It is a map, mapping clients to the set of files they are currently writing to. 

* What this is not
  * This is not used to lock files for writing, since we have a write-once system. 
  * This is not used for any namespace operations, i.e. it is not necessary to check a file's lease when deciding to delete a file