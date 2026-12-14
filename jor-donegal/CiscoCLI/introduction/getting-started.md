# Getting Started

Create an IOSvL2 switch and name it Core1. It will have 16 ports by default, more than we need.

Start the switch and immediately connect via the console; review the bootup process.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3809111052-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FxRpMyC8oFVYcAd6lVljo%252Fuploads%252F6xh2apuq6w2KzyUJz5Y4%252Fimage.png%3Falt%3Dmedia%26token%3D5334a6f4-6475-485b-935b-338a162e7ed0&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=c582789f&#x26;sv=2" alt=""><figcaption></figcaption></figure>

On a physical switch, we will get boot information for the flash memory, see it initializing, uncompressing and loading into DRAM. A power on self-test (POST) check of hardware occurs and we get licensing warning, particularly regarding US export regulations. Finally, we get information on the switch hardware. None of this occurs with the GNS3 image.

Cisco had some terrible security practices, and most network equipment installed does not have the most basic security configuration. With the release of IOS15, Cisco change the way the start-up scripts work. You were always offered the configuration wizard if you booted an unconfigured device. You are still offered this dialogue, but you must set a secure password. And on these newer devices, if you do not set a secret password, the device sets one for you and locks you out!

Mad!

In the IOSvL2 switch, once boot is complete, you get to a command prompt with the hostname, which is the default Switch.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3809111052-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FxRpMyC8oFVYcAd6lVljo%252Fuploads%252FNcsjQuf3zmEUuED2oEu5%252Fimage.png%3Falt%3Dmedia%26token%3Db3944478-7cb0-4971-8c6f-8f7408e804ed&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=4d4d6c9f&#x26;sv=2" alt=""><figcaption></figcaption></figure>

The single **>** symbol means that we are in user mode; we have access to some simple commands only and do not have the ability to do configurations. Press \[**?**] followed by \[**return**] to see a list of the commands available.

To do any serious configuration we need to enter _exec mode_. To do this, type enable followed by \[return]. The tricks we use in Linux will also work here, you can type the first few letters of a command and then \[tab] to finish. Or you can just type the first few letters of a command; typing **en** followed by \[**return**] works fine, and most of us use shortcuts like this.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3809111052-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FxRpMyC8oFVYcAd6lVljo%252Fuploads%252FYswBO02ExaCp6aDEzz9V%252Fimage.png%3Falt%3Dmedia%26token%3D073968fa-8f3c-4bf8-a240-0dda58b6b513&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=95c3069b&#x26;sv=2" alt=""><figcaption></figcaption></figure>

The single # symbol means that we are in _exec mode_.

The show command is one of the most used, to see the current running configuration, type **show run** followed by \[**return**], this will give you the default configuration.

For an exercise, try the command **show version** and figure out its significance.
