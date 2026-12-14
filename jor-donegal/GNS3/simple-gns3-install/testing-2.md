# Testing 2

In this demonstration, I'm going to set up VLANs. For the moment, do not worry too much about what a VLAN is, we will cover it!

Disconnect the two VPCs. You cannot change this switch configuration when its connected.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FZP8Y5SbRnP8x2cT8AzA7%252Fimage.png%3Falt%3Dmedia%26token%3Dd75ace61-c7d0-47ad-8f04-6851674137e9&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=4fdc8f94&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Right click on the switch and select **Configure**.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FGWbD7EWfENaWVBOb94Rf%252Fimage.png%3Falt%3Dmedia%26token%3Df3337e65-c50b-4957-8324-69ee69ec5cdb&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=7525b2b3&#x26;sv=2" alt=""><figcaption></figcaption></figure>

There are a range of configuration options available.

* I can add or delete ports. Add port 8
* It is a bit unintuitive to change the port type. Select the port, use the drop down to change its type, and then press **Add**. Change port 8 to a dot1q port.
* As with many physical switches, by default port types are for access in VLAN 1. To changes VLAN id, select the port, use the drop down to change the VLAN, and then press add.
* Move port 2 and 3 to VLAN 2.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252F8PQ6sQx28ll75uoyKMVJ%252Fimage.png%3Falt%3Dmedia%26token%3D66767df4-7e00-4c9c-8ba3-069ea4fb2eb7&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=81c151e3&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Now connect the VPCs to ports 1 and 2. A ping test should fail; they are in different VLANs.

Disconnect from port 2 and reconnect to port 0 and 1. A ping test should now work.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FrJUJd9cqfFMik9TFS8n3%252Fimage.png%3Falt%3Dmedia%26token%3D7b6dc82b-2c4a-4963-bbe4-cfbdf4ab2642&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=32a9ecf4&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Hover over the switch. You should see all the connection information.

Note that there is no power option and no console, it is an unmanaged switch and an emulation.

## Finally <a href="#finally" id="finally"></a>

Save your work and exit, you can then shut down GNS3.
