# Split Tunnels

When a user makes a VPN connection to a VPN concentrator, they gain access to internal network resources only. There are some options for a remote user to access the Internet.

1. A user may have no access to the Internet once they are connected to a VPN.
2. A user may be permitted to access the Internet via the tunnel. The user’s internet traffic travels through the tunnel to the VPN concentrator and exit through the VPN concentrator’s Internet connection. This allows the user’s internet experience to be as safe as if they were located in their office and allows all the power of the perimeter device (normally a UTM device) to be brought to bear. This is the safest option for business users.
3. Split tunnels leave the remote user accessing the secure LAN via the VPN concentrator but accessing the internet via whatever Internet connection they are on. This is not normally the preferred option from a security perspective.

When configuring business laptops, consideration should be given to forcing all remote business devices through the perimeter UTM firewall. This is much safer than allowing direct Internet access in hotels, airports, etc.

Another option often used is for small business clients to us a commercial VPN service to protect public remote access. Look at PROXPN and understand what the product does and why people use it.

And all this is changing, all the time. As more and more businesses move their applications to the public cloud, so the security boundary moves. It is now quite normal to allow for split tunnels, and for users to access applications like office 365 and one drive directly over the Internet, from wherever they are located.
