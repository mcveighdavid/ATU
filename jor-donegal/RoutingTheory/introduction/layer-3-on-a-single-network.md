# Layer 3 on a single network

We need to recall our exact starting point. Each node has an IP address and a subnet mask. The data communications software (called the stack) in each node therefore knows the number of nodes in its own network, on a typical small network, (256). If a second computer is on the same subnet, it will be within this same range.

<figure><img src="../.gitbook/assets/image (35).png" alt=""><figcaption></figcaption></figure>

Up to now we have looked at MAC addresses at layer 2 and we have seen how every PC in the world has a unique address. There are perhaps 10 billion addressable devices in the world. If we were going to use layer 2, every router in the world would need to know the current location of every device in the world. This is how a mobile phone works and it is feasible with modern technology; it was not when the internet was developed.&#x20;

In the diagram, computer 101 and computer 102 are connected to a switch, in the same LAN and broadcast domain. Although they can send frames directly to each other, most application use the full stack and will want to use layer 3 and above for communications. Both computers will need to have IPv4 addresses on the same subnet, or they will not be able to communicate.

Computer 101 has a MAC address of 00:0C:29:79:D1:86 and an IPv4 address of 192.168.1.101/24 Computer 201 has a MAC address of 00:0C:29:DC:A6:4B and an IPv4 address of 192.168.1.102/24

<figure><img src="../.gitbook/assets/image (36).png" alt=""><figcaption></figcaption></figure>

If the two computers on the same broadcast domain need to communicate, they need to send Ethernet frames to each other with encapsulated IPv4 packets. But to do this, they need to know each other’s MAC address. The protocol to find this is called _Address Resolution Protocol_ (ARP).&#x20;

Computer 101 sends an ARP to the Ethernet broadcast address with the question; “Who has 192.168.1.201? Tell 192.168.1.100”. Computer 201 sees this broadcast and responds with an Ethernet frame to Computer 101 with its own MAC address. Computer 101 then knows where to send its Ethernet frame.&#x20;

Each computer which has an IP stack has an ARP table and we can check this with the command&#x20;

```
arp -a -v
```

Check each entry and make sure you know why it is there. All the entries shown are local on Computer 101’s network adapter.

For Computer 101 to exchange IPv4 packets with Computer 201 they are both going no need to resolve each other via ARP. As my ARP table above shows, I do not know here computer 201 can be located. I am going to use a tool called Wireshark to look at the packets/frames exchanged and I have just executed a ping.

<figure><img src="../.gitbook/assets/image (37).png" alt=""><figcaption></figcaption></figure>

## Analysis

* Frame 2: Computer 101 sending an ARP to try to find Computer 201&#x20;
* Frame 3: Computer 201 responds with its MAC address&#x20;
* Frame 4: Computer 101 sends a first ping to Computer 102&#x20;
* Frame 5: Computer 201 does not know the MAC address to reply to the ping, it does an ARP for Computer 101, MAC address.&#x20;
* Frame 6: Computer 101 replies with its MAC address&#x20;
* Frame 7: Computer 201 give a response to the first pin.

<figure><img src="../.gitbook/assets/image (38).png" alt=""><figcaption></figcaption></figure>

The result of the ARP is that Computer 101 know the MAC address of Computer 201 and rerunning the ARP command confirms this.
