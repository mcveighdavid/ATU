# IPSEC Tunnels

IPSEC is a standardized technique for providing either site-to-site or client to site VPNs. It is a collection of protocols which work together to achieve secure communications.  A good general overview of the entire IPsec protocol can be found in RFC4301 “Security Architecture for the Internet Protocol”. It works by encapsulating other protocols within IPSEC.

&#x20;Generally, we seek to achieve:

* Authentication, to verify the identity of both ends
* Data integrity, or HMAC, to prove that encapsulated data has not been tampered with as it traverses a potentially hostile network
* Confidentiality, or encryption, to ensure that only the intended recipient can read the message.
