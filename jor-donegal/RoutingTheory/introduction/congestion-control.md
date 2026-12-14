# Congestion Control

With many computers connecting across many networks, it becomes very difficult to predict traffic loads and congestion becomes a real possibility. Most computer traffic patterns are bursty, that is traffic from individual nodes comes in brief, unpredictable bursts. When this is aggregated amongst many nodes, the traffic patterns become a bit more predictable.&#x20;

On my old home broadband connection, I had almost unlimited bandwidth during the working day. At 1800 when everyone went home and began using the Internet recreationally, my available bandwidth dropped completely.&#x20;

We need a way to do congestion control in any useful layer 3 network.&#x20;

_Buffers_ are special memory which stores packets before forwarding them. We can buffer packets and then forward them in a more even manner; this is called _traffic shaping_.&#x20;

We can buffer at end nodes or in the router interfaces. We may use complex mathematical models to optimize this process, these are called _queuing algorithms_. The downside with buffers is that they cause time delay in the exchange of packets. We will see when we look at layer 4 that the time delay or latency of a network is a determining factor in its throughput.
