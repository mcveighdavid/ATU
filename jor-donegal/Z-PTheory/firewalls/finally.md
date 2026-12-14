# Finally

## Zoning

If I am designing an SME infrastructure, I'm going to zone it, anything I can separate out, I will.

## Data Centre Firewall

I will look at the internal data flows and services and I'll segregate the LAN services and LAN application servers and give each a subnet, behind a data centre firewall.&#x20;

For example, telephony. The PBX, PBX accounting & management, voicemail will sit on an isolated subnet, where only the VoIP phones can reach. I'm going to presume the PBX equipment is from a single vendor, they will be able to VPN into this subnet only for remote maintenance. If back authentication is required, I'll put in a rule to allow access to Authentication, Authorization and Accounting (AAA).

And then I'll do the same for all the other applications.

## Perimeter Firewall

Then I'm going to look at all the things I need at the perimeter to allow for outbound/inbound Internet traffic, I mentioned these in as UTM. I will focus on that firewall protecting me from the Internet and the Internet from me (!). Most firewalls have a DMZ connection, so I can publish DNS, Mail, Web etc directly to the Internet. We use these less and less.

## Publishing

If I'm publishing to the Internet then unless its trivial (and I can use the DMZ of my Internet firewall) I'm going to have a separate infrastructure. I'll still use a firewall, but probably a web application firewall. I'll have a load balancer and probably terminate my SSL sessions at that layer. And I'll have further layers of firewalls depending on my application infrastructure.

