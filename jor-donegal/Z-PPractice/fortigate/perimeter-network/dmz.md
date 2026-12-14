# DMZ

We can have many DMZs. Where we have an application that must be visible from the Internet, we will typically locate this in a DMZ. However, if we have multiple applications which we want to expose to the Internet, we should not put them in a single DMZ. Our specification for DMZs will be similar to that for VLANs. Devices which are part of a single application and which must inter-communicate should be in a single DMZ. Many SMEs will ignore this and configure a single DMZ.

Another design principle is that we work on the basis that any device in the DMZ **will** be compromised. We never use the word “may”. Any host computer in a DMZ will be configured as a bastion host.

If we have multiple devices in the DMZ then we will need a switching infrastructure. On a LAN, we normally configure a management interface on every switch, and have that available through the management VLAN. But we also treat the switch which services the DMZ as being potentially compromised. We normally isolate its management from that of the internal LAN.

For any of my practical exercises, we will configure a simple GNS3 switch in the DMZ.

## Example

If I want to add servers to the DMZ, I need to create a NAT/PAT mapping, which Fortinet call a virtual IP. This example was done on my home network with a layout as shown.

<figure><img src="../../../.gitbook/assets/image (24).png" alt=""><figcaption></figcaption></figure>

* A device pi-dev1 (192.168.255.110) is placed on the DMZ. This runs my script **udp\_server.py** as demonstrated in my scripting module, with port 1023 listening.
* A device pi-ptp51 (192.168.1.51) is placed on the INTERNET network, so it appears as if it is on the Internet from the firewall perspective. This runs my script **udp\_client.py** as demonstrated in my scripting module, sending to the firewall, port 20023.

I configure the firewall as shown, firstly with the NAT/PAT or Virtual IP (VIP) in Fortigate's language.

<figure><img src="../../../.gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>

I create a firewall policy rule. Note that the destination is the VIP, Telemetry. I could also tighten down the ports etc. which could be accessed. When I'm creating rules, I leave them wide at the start to get things working, and then tie the rules down one change at a time.

<figure><img src="../../../.gitbook/assets/image (26).png" alt=""><figcaption></figcaption></figure>
