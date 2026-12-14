# RIPv2 Protocol

Each RIP router will send out a request message every 30 seconds (default) on every RIP enabled interface using multicast address 224.0.0.9 and UDP port 520.

<figure><img src="../.gitbook/assets/image (70).png" alt=""><figcaption></figcaption></figure>

The most common commands are Request (1) and Respond (2). After start-up, a RIP enabled router issues a request command on each RIP enabled interface. After that it will continue to advertise its routes every 30 seconds (set by a timer).&#x20;

n examination of a request command shows no real information. A respond command is detailed and includes information relating to networks being advertised and a default route if its available (typically to the Internet).

<figure><img src="../.gitbook/assets/image (71).png" alt=""><figcaption></figcaption></figure>

We again see how useful Wireshark is for understadning a protocol.
