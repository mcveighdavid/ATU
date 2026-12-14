# Networks and Nodes

The Internet is made up of networks (groups of computers which are directly interconnected) and nodes (the devices like PCs, servers, laptops).&#x20;

A router is a device which routes packets from one network to another. This implies that every network need a unique number which identifies it. Each node on each network also needs to be uniquely identifiable…..and we have 32 bits!

It is hard to read a list of 32 undifferentiated bits, so we break them up into groups of 8, just for easy reading. We call these _octets_ and we refer to the rightmost as the first octet and the leftmost as the fourth octet.

<figure><img src="../.gitbook/assets/image (31).png" alt=""><figcaption></figcaption></figure>

Still not so easy to read.&#x20;

One of the common ways we represent an IP address is with _dotted-decimal notation_. We take each group of 8 bits, convert it to decimal and put a dot between each group. The binary address above becomes;

<figure><img src="../.gitbook/assets/image (32).png" alt=""><figcaption></figcaption></figure>

If we have 32 bits, we can identify the network using part of the 32 bits and we can identify the nodes by using the rest of the address.
