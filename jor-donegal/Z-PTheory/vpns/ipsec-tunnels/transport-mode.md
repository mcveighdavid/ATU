# Transport Mode

In transport mode, the communications occur between the end-point devices in a L2TP (layer 2 tunnelling protocol) tunnel. Transport mode directly encapsulates and protects the fourth layer (transport) and above.&#x20;

The original IP header is not protected, and no additional IP header is added. Only the payload in encrypted. Transport mode is typically used from host <-> host or host <-> gateway. The protocol protects the higher level application data passed down to IP from the transport layer. The message is processed by AH/ESP and the appropriate headers are added in front of the UDP or TCP header. The IP header is then added in front of that. Normally the transport layer packages data for transmission and sends it to IP. From IP's perspective, this transport layer message is the payload of the IP datagram. When IPSec is used in transport mode, the IPSec header is applied only over this IP payload, not the IP header. The AH and/or ESP headers appears between the original, single IP header and the IP payload.

<figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>
