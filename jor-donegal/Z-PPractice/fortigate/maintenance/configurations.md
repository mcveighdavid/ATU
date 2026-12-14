# Configurations

Under the admin tab, select Configuration -> Backup.

<figure><img src="../../../.gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>

On a production system, we always encrypt the backup.

If you encrypt the backup you need the password and a Fortigate of the same revision to restore the configuration.

If you do not encrypt your backup, it is very easy to read configuration file which is very handy for maintenance. Passwords and security keys are all hashed, so the information leakage from an unencrypted backup is minor.

<figure><img src="../../../.gitbook/assets/image (19).png" alt=""><figcaption></figcaption></figure>

Note the header tells me the model and firmware.

If I am trying to figure out how to script something, I may configure using the GUI, then do a diff on the backup text file to see what has changed.

These days I use GITHUB to save code and configurations and all the tools I need are built in. There are command line tools for this type of text processing.
