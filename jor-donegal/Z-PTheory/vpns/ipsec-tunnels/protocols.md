# Protocols

## Authentication Header (AH) <a href="#toc469410939" id="toc469410939"></a>

Authentication Header (AH) provides authentication and message integrity but does not encrypt the contents (definitions from X.800 standards). It provides connectionless integrity, data origin authentication, and an optional anti-replay service. AH is an appropriate protocol to employ when confidentiality is not required. AH was defined in RFC 2402, November 1998 and was superseded by RFC4302 in December 2005. AH uses IP protocol number 51.

&#x20;AH provides authentication of either all or part of the contents of a datagram through the addition of a header that is calculated based on the values in the datagram. It uses a hashing algorithm and a key known only to the source and the destination. A security association (SA) between the two devices is set up that specifies these particulars so that the source and destination know how to perform the computation but nobody else can.

## Encapsulating Security Protocol (ESP) <a href="#toc469410940" id="toc469410940"></a>

Encapsulating Security Protocol (ESP) as defined in RFC4303 provides for authentication (the verification of the identity of the sender), confidentiality (encryption of data such that it can only be read by the key holder) and message integrity (the assurance that data was not tampered with in transit). ESP is the data channel of IPSEC. ESP uses IP protocol number 50. The original implementation of ESP could not work behind a NAT as is does not have port numbers. NAT Traversal (NAT-T) was added to the specification and when NAT’d ESP uses IP protocol number 17 and UDP port 4500. ESP is defined in RFC 1827, August 1995 and was superseded by RFC 2406, November 1998. The Encapsulating Security Payload protocol may provide confidentiality (encryption), and limited traffic flow confidentiality.  It also may provide connectionless integrity, data origin authentication, and an anti-replay service.&#x20;

## Security Associations <a href="#toc469410941" id="toc469410941"></a>

Security associations (SA) are a fundamental building block of IPSEC; SAs provide the security services to the traffic carried by IPSEC. Security services are provided to an SA using AH or ESP but not both. Multiple SAs may be used to implement the security policy for any particular tunnel. The term security association bundle or SA bundle is applied to a set of SAs through which traffic must be processed to satisfy a security policy. If both AH and ESP protection are applied to a traffic stream, then two (or more) SAs are created to provide protection to the traffic stream.

For a minimum functional IPSEC tunnel, to secure, bi-directional communication between two parties, two SAs are required, one in each direction. A security association is uniquely identified by a triplet consisting of a Security Parameter Index (SPI), an IP Destination Address, and a security protocol (AH or ESP) identifier.

* The Security Parameter Index (SPI) is a 32-bit number that is chosen to uniquely identify a particular SA for any connected device. The SPI is placed in AH or ESP datagrams and links each secure datagram to the security association. It is used by the recipient of a transmission, so it knows what SA applies to a datagram.
* IP Destination Address: The address of the destination device for the SA.
* Security Protocol Identifier: Specifies whether this association is for AH or ESP. If both are in use with this device, they have separate SAs.

## Internet Key Exchange (IKE) <a href="#toc469410942" id="toc469410942"></a>

Participants in a secure channel (peers) need to authenticate, negotiate encryption protocols and checksums, exchange keys; we must establish the protocols and keys to be used by both sides of the transaction. This set of rules is called a Security Association (SA). If the SAs on both sides cannot establish common protocols, a tunnel cannot be created.

&#x20;The cryptographic infrastructure required to establish an SA is Internet Key Exchange (IKE) and IKE could be considered as the control channel for IPSEC. IKEv1 was defined in RFC2409 and superseded by RFC 4109. IKEv2 is defined in RFC4306; It simplified and rationalized standards and added NAT traversal.

&#x20;IKE negotiation is divided into two phases.

&#x20;In phase 1, each endpoint of the tunnel connect, one side is an initiator, and the other is a responder. Their communications channel is not secure and neither end has securely identified the other. They need to create a temporary bidirectional secure channel. There are two ways this can be done, main mode and aggressive mode.

Diffie-Hellman Key Exchange is used as a technique to generate a shared key usable by both sides, but which cannot be discerned by an eavesdropper. I will not go into the algorithm here, but it is not complicated, do some reading to understand it. This new private key is used to calculate additional keys for symmetric encryption and authentication.

<figure><img src="../../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

Internet Security Association and Key Management Protocol (ISAKMP) is part of IKE and is the protocol which specifies the mechanics of key exchange.

Phase 2 defines algorithms and keys for other protocols exchanged over the channel established in phase 1. It results in two unidirectional IPSEC SAs for the ESP protocol. Phase 2 periodically renegotiates keys, and you should understand the implications of perfect forward secrecy; do some background reading. There may be multiple phase 2 SAs.

<figure><img src="../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

IKE uses IP protocol number 17 and UDP port 500. Where NAT is used, UDP port 4500 is also assigned.
