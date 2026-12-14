# DHCP Request

On receipt of the offer, the client will respond with a DHCPREQUEST to retain that IP address. Remember, multiple servers may simultaneously provide offers, the only allocation will be from the server which receives the DHCP request.&#x20;

<figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

The client should check for duplicate IP addresses before accepting the lease. This is normally done by performing a gratuitous ARP, asking the subnet if someone already has that address.
