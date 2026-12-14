# Router ID

Each router will have a unique ID, a 32-bit value commonly implemented as if it were an IP address. This is essential as the same router might have multiple routes to the same destination via different subnets. We cannot identify a router by its interfaces alone. If we do not manually configure a router ID, OSPF will use the highest value IP address on the routers interfaces when its process starts.

Normal practice is to create a loopback interface on each router. This will typically have a /32 mask and be advertised throughout the network as a node/network.

It is good practice to manually set the router id. For most vendor’s equipment, if you do not set the router id, it will take a default value, like a loopback address. Most people try to use predicatable schemes; if I was designing a site that used the 10 address space, I would use 10.255.255.x for loopback/routerID. Router 12 would be 10.255.255.12, etc.&#x20;
