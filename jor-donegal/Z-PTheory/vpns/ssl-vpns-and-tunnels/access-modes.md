# Access Modes

The simplest implementation of an SSL VPN is to use a web browser and log in via a portal page. It is recommended to back-authenticate to the private network’s AAA; individual or group accounts on the perimeter device are to be avoided. In this mode, the VPN acts like a reverse proxy, allowing an external user to consume an internal service. All interaction with the internal network must be done from the browser. External network applications running on the user’s laptop cannot send data across the VPN.

Port forwarding access makes this more flexible. Client software is required, that acts as a local proxy and IP traffic is forwarded to this proxy which redirects packets to the SSL VPN gateway.

In tunnel mode, client software is again required. This creates a virtual adapter on the remote client and the resulting functionality is like an IPSEC VPN. Resources can be accessed on the remote network via the tunnel and any application on the client can function.
