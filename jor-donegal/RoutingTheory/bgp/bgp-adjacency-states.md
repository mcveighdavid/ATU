# BGP Adjacency States

Just as with OSPF, BGP routers must establish a neighbour adjacency. Unlike OSPF, this must be manually configured on both sides, there is no peer discovery mechanism. If you have a router you can use the debug ip bgp command to see these states; this does not work in Packet Tracer 6.x.

#### Idle <a href="#toc464379212" id="toc464379212"></a>

Initially, a BGP process is idle, waiting for a start event. Neighbours must be configured manually. In this state, the router tries to connect to other neighbours and listens for connection attempts.

#### Connect <a href="#toc464379213" id="toc464379213"></a>

BGP is waiting for a TCP 3-way handshake to complete. If it fails, the state becomes Active. If it is successful, the state becomes OpenSent.

#### Active <a href="#toc464379214" id="toc464379214"></a>

BGP will await another TCP handshake to complete. If the ConnectRetry timer expires, then the connect state becomes Active again. If it is successful, the state becomes OpenSent.

#### OpenSent <a href="#toc464379215" id="toc464379215"></a>

BGP is waiting for an open message from its neighbours. If it gets a good Open message, it will respond with a Notification message and goes back to idle. BGP now sends KeepAlive messages and resets its KeepAlive timer.

#### OpenConfirm <a href="#toc464379216" id="toc464379216"></a>

The BGP process receives a KeepAlive message from its neighbour. Now the process moves to the Established state. If an update or KeepAlive message is received, the hold timer is reset. If a notification message is received, the state becomes idle.

#### Established

The BGP neighbour adjacency is complete.

<figure><img src="../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

The flowchart is useful for debugging.
