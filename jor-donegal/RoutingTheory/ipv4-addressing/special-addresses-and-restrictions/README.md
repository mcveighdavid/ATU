# Special Addresses and Restrictions

We sometimes need a way to broadcast an IP packet to an entire network. In IPv4 we reserve the very last address in any network as the layer 3 _broadcast address._&#x20;

We also need a way to refer uniquely to a network, _a network address_. The first address in every network is the one where the node number is zero. This address is reserved for the special purpose of referring to that entire network.&#x20;

For example, if I refer to;&#x20;

* 172.16.0.0/16, I am referring to the entire class B network, not to an individual node and its broadcast address would be 172.16.255.255
* 193.1.80.0/24, I am referring to the entire class C network and its broadcast address would be 193.1.80.255.&#x20;

This can be a bit complicated and the last octet may not always be zero! Consider the case where we want to link two routers together by the most economical possible subnet. If we have two nodes, but we also need an IP address for the network and one for the broadcast address, then our smallest normal network is a /30 with four IP addresses.

<figure><img src="../../.gitbook/assets/image (28).png" alt=""><figcaption></figcaption></figure>

Imagine we are an ISP and we want to link customers using the private address 192.168.0.0/24, in the most economical way possible.&#x20;

Look at the /30 planning table below. Ignore subnet zero for now.&#x20;

Subnet one will have a network address of 192.168.0.4/30. The two routers will be 5 and 6 respectively and the broadcast address will be 7.&#x20;

This works perfectly and is commonly used by ISPs. We could in fact have 256/64 = 64 such subnets per class C address.

<figure><img src="../../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>

We will usually avoid using the first subnet (0) and the last subnet (63).&#x20;

The network address of subnet zero is not just its network address, but is also the network address of the whole class C. Similarly, the broadcast address of subnet 63 is also the broadcast address of the whole subnet.&#x20;

There are ways of using these subnets and some equipment will allow you to, but by convention, we usually do not.
