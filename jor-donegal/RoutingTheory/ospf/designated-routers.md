# Designated Routers

In a subnet on a network segment there could be many routers. We might configure the head office of a large WAN with routers all connecting back to a common broadcast domain.  It would be very wasteful if many routers on the same subnet separately maintained and communicated full copies of the link-state database.

In a full mesh of _n_ nodes, this requires;

<figure><img src="../.gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>

This does not scale very well.

<figure><img src="../.gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>

Instead, on each segment the router with the highest ID will become the designated router or DR. This router will communicate LSAs for this entire subnet and the other routers will not replicate this traffic, as it will be identical. The router with the second highest ID will become the backup designated router or BDR and this router will become the DR if the current DR is reset or unavailable. All other routers will show a status as DROther; these are participating routers.

There are five separate types of OSPF protocol packets.

1. Hello packets are used to discover and maintain neighbour relationships
2. Database Description (DD or DBD) packets are exchanged when an adjacency is being established.
3. Link State Request packets (LSR) are used by a router to request updates for specific entries in the LSDB.
4. Link State Update packets (LSU) are used to flood Link State Advertisements (LSA) to the next router.
5. Link State Acknowledgment packets (LSAck) returns the LSA to confirm receipt.

If a new router with a higher priority is connected, it cannot pre-empt the existing DR until an election reoccurs.

\


<figure><img src="../.gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>

&#x20;A typical sequence would be;

1. The DROther sends a DD to a multicast address of 224.0.0.6, the “all DR” address.
2. The DR and BDR see this and the DR responds to the DROther by unicasting the DD back to the DROther.
3. The DR then multicasts the DD to 224.0.0.5, the “all OSPF routers” address.
4. Each router then unicasts the DD back to the DR as an acknowledgement.

DROther routers only need to form an adjacency with their DR, not with DROther routers, as they will only exchange database information with the DR.

On a point-to-point link (which would be very common for WAN connections) the status of a working link will show as FULL/- with no indication of DR/BDR.
