---
description: Virtual Private Networks
---

# VPNs

Virtual Private Network (VPN) technology is used as a standard technique to provide links from site-to-site, or to allow access for remote clients to services in a secure site. A VPN could be viewed as a tunnel across the Internet or any untrusted network; data transacting this tunnel is encrypted and cannot be read or changed by an attacker. The two most common technologies used are IPSEC and TLS/SSL tunnels.

Many devices can terminate a VPN; we could use a dedicated device, a router, a firewall, a UTM device, or even a Windows or an OpenVPN server. We need a generic term; for the sake of simplicity, in this document, I will call the termination device a VPN Concentrator.

The main purposes for which we use this technology are:

1. Client-to-site connections to allow remote users to access a private network, across the internet.
   1. Where we want to offer unlimited access (for example, to technical staff) we use an IPSEC VPN and it appears as if the remote laptop is on the private network.
   2. Where we want to expose applications externally, we use an SSL VPN and limit the remote access to a particular application. This might be suitable for sales staff.
2. Site-to-site VPNs are used where we want to connect two sites together, over the Internet or other networks which are out of our control.
   1. Traditionally, we used lease lines/MPLS circuits to connect branch offices to head office. We trusted that a lease line was secure. This is not acceptable anymore, even over a lease line, we will use VPN technology to secure the connection.
   2. Connecting a remote branch office to head office is most inexpensively done using an Internet connection, with VPN technology used to secure the connection.

The characteristics of the VPN technology we use are:

1. That the link is encrypted such that no one can eavesdrop on the connection.
2. That the link is tamper-proof, the data within the link cannot be changed.
3. That authentication is used so only authorised users can access the resources.

The weakest link in a VPN solution may be the remote client. There are steps we can take to ensure a client is appropriate as it connects. Many VPN solutions will allow for additional security checks on the client. Typically, you will check for up-to-date anti-malware and check to ensure the client firewall is switched on. Another good security practice is to limit the IP addresses a host can access the VPN concentrator from. For example, I could allow access only from my (fixed) home ISP address, or from the possible range of my mobile provider. As with all aspects of security, monitoring and logging should be switched on and tested before the service is implemented.

With the emergence of SD-WAN, these techniques are being added to in real-time! Do some background reading.
