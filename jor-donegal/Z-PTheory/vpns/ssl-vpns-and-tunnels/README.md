# SSL VPNs and Tunnels

A standard technique for securing sessions between a web client and a web server would be to use Secure Sockets Layer (SSL) or more recently Transport Layer Security (TLS). SLL was originally developed by Netscape and reached its ultimate version in 1996. It served as a basis for TLS V.1 which was released as RFC2246. TLS v1.1 was released as RFC 4346 and TLS 1.2 was defined in RFC 5246 in August 2008. TLS 1.3 was defined in RFC 8446 in August 2018.

The concept behind SSL was to develop a protocol to run between the lower network and transports layers and the upper application layers. SSL Server Authentication allows a user’s browser to confirm a server’s identity using a public key issued by a certificate authority which is trusted by the client. SSL Client Authentication works in the same manner. Encryption is also supported, allowing both privacy and prevention of tampering.

RCF2246/4346 defines the primary goal of Transport Layer Security (TLS) as “_to provide privacy and data integrity between two communicating applications_”.  The protocol provides for encryption/confidentiality, authentication, and message integrity. Using X.509 certificates and asymmetrical public keys, a client and a server can exchange symmetrical private keys which are valid for one set of exchanges.

Many equipment vendors provide VPN Client Software, for an endpoint to easily be configured and to consume a VPN resource. However, with an SSL VPN, the client may be as a simple as a web browser. Once a user has logged in, no other settings are required. As the HTTPS protocol is ubiquitous, there are normally no issues with blocked ports or firewall access. This is excellent when working with non-technical remote users.

SSL-VPNs tend to be implemented on perimeter devices and are vendor specific to that device. Setup is normally very simple, with no user configuration. Experience has shown that less user support is required using SSL VPNs than alternatives.
