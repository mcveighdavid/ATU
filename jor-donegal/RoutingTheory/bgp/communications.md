# Communications

BGP uses TCP on port 179 for communication between neighbours. RIP and OSPF either run directly on top of IP or use UDP.

<figure><img src="../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

A BGP header consists of;

* A 16-bit marker set all ‘1’s
* A 2-byte length field (19-4096) indicating the total length of the message
* A **type field**; there are several different types, originally four.

<table><thead><tr><th width="194">Type</th><th>Description</th></tr></thead><tbody><tr><td>1</td><td>Open</td></tr><tr><td>2</td><td>Update</td></tr><tr><td>3</td><td>Notification</td></tr><tr><td>4</td><td>Keep-alive</td></tr></tbody></table>

1. Both sides of a BGP session begin with an open message, including the BGP version, routers AS number and IP address.
2. Updates are used to list new or withdrawn routes. They use a format called Network Layer Reachability Information or NLRI.
3. Notifications are generally sent to indicate errors.

When you register your AS, you are required to declare information about your AS in a Routing Registry (RR). These records are in a format specified by Routing Policy Specification Language (RPSL) defined in [RFC 2622](https://www.rfc-editor.org/rfc/rfc2622).
