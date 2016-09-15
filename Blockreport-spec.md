* Kyler

* What is is it/What does it do
   * A message from the datanodes to the namenode letting it, the namenode, know what blocks that datanode has. It helps the namenode maintain knowledge of where blocks are, if they're out of date, etc.
* How is it used
   * 
* Why does it matter
   * 
* How it works
   * 
* Performance concerns
   * None. This is a lightweight message, containing only what is needed for the namenode to maintain knowledge of the states of the various datanodes.
* Additional (staleness/corruption)
   * The filesystem will not serve up blocks from "stale" datanodes. A datanode will be considered stale when it has missed three heartbeat.
   * The filesystem will not serve an old generation of a block. This is trivial to enforce, given that the namenode maintains filesystem metadata and will be aware of when a block has an incremented version number.
