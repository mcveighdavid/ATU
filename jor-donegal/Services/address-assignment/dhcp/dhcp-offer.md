# DHCP Offer

The DHCP server receives a DHCPDISCOVER and reserves IP address, making a lease offer to the originating host. The server may directly respond with a DHCPOFFER.&#x20;

<figure><img src="../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

Alternatively, a relay agent may forward the request to the server identifying the originating subnet. The server will respond via the relay agent.
