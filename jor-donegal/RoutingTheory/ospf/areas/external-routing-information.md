# External Routing Information

With OSPF, we use a single routing protocol to route our entire network. However, there are a range of reasons why we may want to incorporate the information from other routing protocols into OSPF; or to inject routes from OSPF into other routing protocols. In these cases, we establish an autonomous system border router or ASBR.

&#x20;

<figure><img src="../../.gitbook/assets/image (14).png" alt=""><figcaption></figcaption></figure>

Typically, where we connect to the Internet, we will use BGP as an exterior gateway protocol. Our ASBR will run OSPF on its internal networks and BGP on the external ones.

Another example might be in an ISP where cheap customer premises equipment (CPE) will only run RIPv2. In these cases, RIPv2 can be injected into OSPF and a summary route used to describe the RIP part of the network. Technically, the router which receives RIP routes and passes them into OSPF for the rest of the network is also an ASBR.

<figure><img src="../../.gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

&#x20;We built an ISP type network like this in the period before 2010.
