DataNode Teams and Structure:

-    Interactions with Namenode: Ethan, John, Steven (working with Nich on Namenode)
  * Heartbeats, block reports, handshakes, initialization + registration

- Interactions with client: Lauren, Allison, Caroline, Christian
  * Client reads/writes
  * Possibly how the datanode interacts with the underlying filesystem. Could depend on just Java. We can think about this later as independent category. 
  * Checksums

- Interactions with datanodes: Steven, John
  * API concerns for what data structures are passed between datanodes
