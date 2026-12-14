# Operations

The normal sequence to set up an SSL VPN service is to:

1. Set up user accounts and groups. You should always back-authenticate to AAA, local users and groups on the VPN concentrator do not scale and do not manage well. Where possible, use two-factor authentication.
2. Configure the portal, this is the landing page the user will see when they login. You can configure different portals per group (realms).
3. Configure the SSL VPN settings.
   1. Will you use a public certificate or a self-signed certificate?
   2. If using a self-signed certificate, how will you distribute it to clients?
   3. Which port should you use…443 may already be in use for remote management of the VPN concentrator.
4. Create policies for access to the internal network.
5. Create policies to allow for internet access through the VPN.
