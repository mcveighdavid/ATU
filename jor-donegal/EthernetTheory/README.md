# Introduction

In previous notes I note that data communications can be abstracted as seven layers. These seven layers are described in various ways and the language used to describe them can be very inaccessible.&#x20;

The simplest way to describe layer two is that it is the layer which allows a computer on a network to talk to another computer on the same local area network (LAN). Layer two connections can also be used between directly connected devices in a wide area network (WAN), but let’s park that definition for now.&#x20;

The most common protocol used for layer two is Ethernet, it has been in development since the 1970s, it has been standardized since the early 1980s and it has been the dominant layer 2 technology since the late 1990s. Before this time, there were many layer 2 protocols, any of which might have emerged as the dominant technology. &#x20;

Banks and big business used IBM technology and favoured Token Ring (IEEE802.5). The last release of Gigabit Token Ring (IEEE 802.5z) was c. 2001.

Token Bus (IEEE802.4) was developed by General Motors, primarily for industrial use. This standard is now obsolete.

&#x20;For backbone connectivity, Fiber Distributed Data Interface (FDDI) was available, and it had some nice design features in its topology. With the emergence of the much cheaper and simpler Fast and Gigabit Ethernet, it ceased to be a competitive technology.&#x20;

And finally, my old favourite, Asynchronous Transfer Mode (ATM). This was the solution to network contention, security, prioritization, etc. It would probably fix a rainy day! This was probably the best of the L2 technologies, but like with Betamax video recorders, the market went a differnt way.&#x20;

Take some time to do a little background reading regarding this.&#x20;

Ethernet is rarely used on its own, even in communications between nodes on the same network. Higher level protocols are more useful and at the application layer, Ethernet is almost transparent; we use layer 3 and IP for communications, configuration and programming. Because of the long history, some of the terminology you need to know is complex and arcane. We need to cover some of this history to explain how Ethernet works and why.&#x20;

Data is exchanged at layer 2 in a _Protocol Data Unit_ (PDU) called a _frame_.

## What defines Ethernet?

The IEEE are the most significant professional body in the world of electronics, data communications and computing. Their 802-standard series was intended to cover all the technologies used for a LAN, or layer two network. Most of these technologies are now obsolete and we will not consider them.

Ethernet was standardized as the 802.3 family of standards. This now runs to many volumes! You have full access to these standards on-line through the library database.&#x20;

Feel free to download.
