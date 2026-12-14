# Address Assignment

An ethernet address is burned into the network interface card during manufacture. However, the IPv4 address of a node is dependent on the network it is on and may change frequently between reboots. At layer 3, a certain minimum of information is needed.

1. An IP address
2. The subnet mask
3. A gateway address
4. Some mechanism for name resolution, typically DNS&#x20;

In some cases, it is most appropriate for this information to be statically defined. For servers and infrastructure, this is almost always the case. However, for hosts which can change networks frequently, dynamic allocation as necessary. Somehow, we must be able to bootstrap hosts such that they can operate on an IPv4 network.&#x20;

Manually configuring computers attached to a network is a time-consuming and error-prone process. Dynamic Host Configuration Protocol is an automatic configuration protocol used on IP networks. DHCP allows a computer to be configured automatically eliminating the need for intervention by a network administrator. It provides a central database for keeping track of computer’s IP allocation, this prevents two computers from accidentally being configured with the same IP address.

Although we could survive with static allocations of servers and fixed equipment, laptops and mobile devices need flexibility.

DHCP provides one of our key diagnostic and management information sources for a LAN and may integrate with other services (DNS, WINS) to provide an integrated and “joined up thinking” approach. The ultimate joined up approach exists on modern active directory-based networks, where AAA, DNS, and DHCP all integrated and logged in a coherent manner.  
