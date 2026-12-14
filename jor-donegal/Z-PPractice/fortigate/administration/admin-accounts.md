# Admin Accounts

In an SME, you may have more than one user. Each user should have their own account and only use that account. The password for the admin account should be long and unwieldy so no one is tempted to use it!

In larger organisations, administrator access is via centralised AAA, via RADIUS or Active Directory.

<figure><img src="../../.gitbook/assets/image (4) (1).png" alt=""><figcaption></figcaption></figure>

In any modern environment, you must use _Two Factor Authentication_ (TFA). I have obfuscated my TFA token key code! When I work on production systems, I use a physical dongle.

<figure><img src="../../.gitbook/assets/image (5) (1).png" alt=""><figcaption></figcaption></figure>

I can also use a mobile app as TFA.

<figure><img src="../../.gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

Most devices have a recovery mode if you lose the admin password, there is a recovery procedure which requires you to physically access the Fortigate.

Another way to improve security is to restrict access to trusted hosts only. You can specify which IP address the administrator must access the firewall from.

<figure><img src="../../.gitbook/assets/image (7) (1).png" alt=""><figcaption></figcaption></figure>
