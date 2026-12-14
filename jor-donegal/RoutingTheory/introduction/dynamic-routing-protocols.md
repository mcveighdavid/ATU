# Dynamic Routing Protocols

Each small site with one or more LANs will utilise a router. To connect to another site, there will almost always be diverse paths for reliability. Packets can travel by any valid path and if any path exists between two nodes, communications should be possible. For this to work, routers must be able to exchange topology information. The protocols to do this are called _dynamic routing protocols_, these will be covered in later notes. These protocols allow every router to learn paths to every network.&#x20;

<figure><img src="../.gitbook/assets/image (42).png" alt=""><figcaption></figcaption></figure>

There must be an agreed upon metric, such that a router can decide on the optimal path. If there is a topology change, the routers must be able to respond immediately and automatically.
