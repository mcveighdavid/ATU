# Layer 3 between networks

The layer 3 approach is to uniquely identify networks and then uniquely identify each node on each network. The combination of the two gives us a globally unique address.

<figure><img src="../.gitbook/assets/image (39).png" alt=""><figcaption></figcaption></figure>

In the diagram;&#x20;

* Network 1 uses the IPv4 address range 192.168.1.0/24
* Network 2 uses the IPv4 address range 192.168.2.0/24
* Computer 101 on Network 1 has a MAC address of 00:12:34:56:78:01 and an IPv4 address of 192.168.1.101
* Computer 201 on Network 2 has a MAC address of 00:34:56:78:91:01 and an IPv4 address of 192.168.2.101

The computer 101 on network 1 needs to communicate with computer 201 on network 2. Ethernet allows frames to be exchanged on a single broadcast domain only, via switches. To move packets of data between networks, we need a new layer 3 device called a _router_. A router has an interface with a MAC address, so it can communicate via Ethernet with all the nodes on each of its connected Ethernet networks. At the Ethernet level, communication is between the computer and the router and they can both use ARP to find each other MAC addresses.&#x20;

The data payload of the Ethernet frame is the layer 3 packet. After a router receives a frame, it strips the layer 3 packet out of the frame and forwards it on to the correct interface. The router has interfaces in more than one network, each interface has an IPv4 address and subnet mask, so the router knows the size of each connected network. That is all the router needs; without any further configuration, the router will pass packets from network to network, as it is directly connected to each. The IPv4 packet is repackaged into an Ethernet frame and sent out on the Ethernet network 2, where it can be received by the Computer 201. At layer 2, communication was between the computer and the router on network 1. Then separately, between the router and the computer on network 2. At layer 3, the communication is between the two computers, end-to-end.

<figure><img src="../.gitbook/assets/image (40).png" alt=""><figcaption></figcaption></figure>

The concept of _encapsulation_ was covered in previous notes.
