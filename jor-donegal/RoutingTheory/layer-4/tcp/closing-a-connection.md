# Closing a connection

Two applications terminate their connection by using a close operation.

<figure><img src="../../.gitbook/assets/image (57).png" alt=""><figcaption></figcaption></figure>

1. The station initiating the close sets the finish (FIN) bit and transmits.
2. The receiver informs the application that the connection is closing and acknowledges.
3. These connections are duplex and must be closed both ways. The receiver now sends its FIN packet.
4. The sender node acknowledges the FIN, this connection is now closed.
