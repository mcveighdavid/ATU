# Tunnel Mode

In tunnel mode, the transport is security gateway to security gateway and the security gateway may provide transport for an entire network. The whole IP packet is encapsulated, and a new IP header is added at the beginning. Tunnel mode is typically used from gateway <-> gateway.&#x20;

In tunnel mode, IPsec is used to protect a complete encapsulated IP datagram after the IP header has already been applied to it. The IPsec headers appear in front of the original IP header, and then a new IP header is added in front of the IPsec header. The entire original IP datagram is secured and then encapsulated within another IP datagram.

<figure><img src="../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

Where we link data centres together, or remote sites to a data centre, this is the most common technique we use.
