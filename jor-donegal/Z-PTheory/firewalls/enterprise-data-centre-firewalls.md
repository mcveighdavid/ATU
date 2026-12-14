# Enterprise Data Centre Firewalls

Consider the discussion so far, that zoning is an effective protection, that services are now centralised and that data flows of vertical through the infrastructure rather than horizontal on the same subnet. There is an obvious next step to protect enterprise servers and services.

Consider a single service infrastructure in an enterprise, the voice systems. There will be one or more private branch exchange (PBX), these days that that may be the conventional server running PBX software. There may be gateways to the Internet, specifically intended for voice traffic over IP. There may be gateways to the existing phone network, similar technology but connecting to the TDM phone network. There may be voicemail servers and billing, reporting and logging services. Each of these functions is tightly coupled and needs regular, reliable intercommunication. And although the vendor of this equipment needs remote access for maintenance purposes, we would not want them to have remote access to any other subnet. Isn’t this a zone? Can we isolate this equipment on a single subnet and only connect it back to the corporate network through a firewall with extremely well-defined access rules?

And we can replicate this methodology with all the services and servers of the enterprise. We refer to this as a datacentre firewall and we began to implement this type of technology around 20 years ago. The Institute assigns the address space 172.24.0.0/16 for this purpose and divided it up into class C sized subnets. Almost every server and service you access is in one of the subnets, isolated from all the others. I can set up almost any conventional firewall with DOT1.q tagging and achieve this goal, I do not need multiple firewalls.

But this does not solve all our problems.

In the world of routing, we had many applications where we needed multiple virtual routers resident in a single router. This is virtual routing and forwarding (VRF). This is incredibly useful in an application like the one above, whether multiple applications have absolutely no overlap and we want to treat them separately. In Cisco terminology this is a context and on Fortigate, this is a Virtual Domain (VDOM).

At the start of the millennium, we wanted to scale up our datacentre firewall. A catalyst 6513 is a very impressive blade-based switch/router and it had the option of a firewall services module (FWSM) with 5 Gb/s throughput. Although it could run many contexts, the licensing costs were prohibitive, and, in the end, this is the main reason we moved from Cisco products. After detailed evaluation, we deployed Fortinet technology, the first 10 VDOMs are free and included in the base licence.

With this capability I can use a single physical firewall and separate out all my services.

It would be much more flexible and powerful if we had a firewall infrastructure where we could delegate some firewalls to applications and their providers. In the case above, imagine if we could delegate the telephony service provider control of their own firewall? We would still need to be able to guarantee security policy, so we would need our own firewall in-line with the delegated one.

Now we can give the supplier external access, but at a level where they cannot get back into the corporate infrastructure. There are many other examples of this scenario. For example, in a large enterprise environment we might have different teams managing different applications. The email team are forever plagued by slow response and poor understanding of requirements of the security team. In this model, control of the delegated firewall can be passed to the application team.

<figure><img src="https://johnoraw.gitbook.io/z-and-p-theory/~gitbook/image?url=https%3A%2F%2F3662647477-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FfFPG2AX8fHTGIskavq6K%252Fuploads%252Fp50U8HDct46kpeJdtUDb%252Fimage.png%3Falt%3Dmedia%26token%3D5502e777-6dee-4f0c-a136-069cc22597f7&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f299494f&#x26;sv=2" alt=""><figcaption></figcaption></figure>

There is another scenario, that of a multi-tenant environment. Imagine this is a single physical site which co-locates the data services bus of multiple businesses. And in all these cases, security policy can still be implemented at the corporate firewall. In the corporate security team still retain control of the delegated firewall. We can play a clever trick, allocating a subnet for links between firewalls using a /30. Now multi-tenant firewalls are completely independent, completely within the control of the tenant, but connected via a root firewall with enterprise controls. This model can be very economical and effective.

<figure><img src="https://johnoraw.gitbook.io/z-and-p-theory/~gitbook/image?url=https%3A%2F%2F3662647477-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FfFPG2AX8fHTGIskavq6K%252Fuploads%252FWBa5MXQ35gQ0iROEwDes%252Fimage.png%3Falt%3Dmedia%26token%3D4e8b3c2d-365b-45ae-bc53-e6ab8db651c8&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f5002743&#x26;sv=2" alt=""><figcaption></figcaption></figure>

\[1] https://www.cs.unm.edu/\~treport/tr/02-12/firewall.pdf

\[2] Mogul, J. C. 1989. Simple and flexible datagram access controls for Unix-based gateways. In Proceedings of the USENIX Summer 1989 Conference. USENIX Association, Berkeley, CA, 203–222.

\[3] https://www.computerworld.com/article/2487425/target-breach-happened-because-of-a-basic-network-segmentation-error.html
