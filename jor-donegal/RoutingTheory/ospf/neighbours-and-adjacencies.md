# Neighbours and Adjacencies

An OSPF process will create an adjacency database to keep track of neighbouring routers. In Cisco routers, the command show ip ospf neighbor will display the contents.

OSPF uses multicast and each router sends hello packets out on every interface which is enabled for OSPF; these are LSA type 1 packets and they egress by default every 10 seconds on a LAN and 30 seconds on older WAN interfaces. This is the hello interval. If no hello packets are received for a set time (usually the hello interval \* 4) then the router is considered dead.

1. OSPF is DOWN when there are no neighbours; it may not show as a state.
2. On non-broadcast networks like frame relay, you may have a status of ATTEMPT where the other router is statically defined.
3. The hello process allows routers which run OSPF to discover other routers which run OSPF. During this stage, the router will show its OSPF status as INIT, denoting initialization; your router is sending out Type 1 LSAs but may not yet have received any; you have one-way communication. These LSAs will contain the RID.
4. Routers acknowledge each other. A message is sent that corresponds to “I saw your HELLO, here is my RID”. The status changes to 2WAY. The routers are now neighbours but will not yet exchange routing information.&#x20;
5. If certain conditions are met (the routers have unique IDs and are in the same area and area type, authentication is OK and timers are set the same) the routers can proceed to form an adjacency with each other. Where a router is Ethernet connected, they begin by exchanging DR information or electing a DR. The status of the OSPF interface will now change to EXSTART. &#x20;
6. Once this is completed, Type 2 Database Description (DBD) packets are exchanged, both routers on the segment exchange the headers of their LSAs and the status changes to EXCHANGE. DBDs are acknowledged by returning a copy of the received DBD.
7. Now that both routers have exchanged the headers of their LSAs, they know which LSAs they need a copy of. If a router is missing an LSA or it is stale, it will form a Link State Request (LSR) in a type 3 LSA and request it. The response is a type 4 Link State Update (LSU) and the Link State Acknowledgement (LSAck) is a type 5 packet. When LSAs are being exchanged, the status will change to LOADING.
8. Once each router has completed exchanging information, they should have identical Link State Databases (LSDBs). An adjacency has been formed and is recorded in an adjacency database. The status now changes to FULL. Prior to this, we don’t actually have OSPF working between the routers. On Cisco equipment. to see the LSDB, type the command show ip ospf database.
9. Now the routers can run the SPF algorithm and populate routing tables, creating the forwarding database. The command show ip route allows you to see the routing table.

Periodically (every 30 minutes by default) a router will re-flood the part of the link-state database for which it is responsible, to refresh the data and overwrite any corrupt or incorrect records.

Whenever a topology change occurs, the router which experiences the change will also reissue its LSA with the change reflected.
