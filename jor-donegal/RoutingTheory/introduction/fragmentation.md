# Fragmentation

Along a network path, we may have technology which will dictate the maximum size of a packet. If a large packet egresses from a computer and travels along a network using different mixes of technology, some routers and links may not support a packet of this size.&#x20;

A _Maximum Transmission Unit_ (MTU) is the largest size packet or frame that can be sent in a packet on a particular link. It may not be possible to tell what this will be for a particular path and as paths may change through a packet-based network during a communications session, we have to have a dynamic way to allow for this.&#x20;

Routers have the capability of breaking up packets into fragments and forwarding them separately. A good layer 3 protocol must be able to signal that packets have been fragmented and have fields to indicate how to reassemble the packet.
