# Admin Port Access

You can also change the port numbers for admin access. This is not a big security benefit; we call it security through obscurity.&#x20;

It may allow you to detect a port-scanning attack more easily.

<figure><img src="../../.gitbook/assets/image (8) (1).png" alt=""><figcaption></figcaption></figure>

On a production system, I disable HTTP but leave the timeout higher than default, it is annoying being logged out after 5 minutes, while in the middle of a configuration.
