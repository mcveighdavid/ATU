# Install IOSvL2

In GNS3, create a new blank project called IOSvL2.

We need to download the IOSvL2 appliance before beginning. I do an internet search for GNS3 marketplace and then select appliances. Locate the Cisco IOSvL2 appliance, click it and download the template.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FYNso5cPx3eofnFmB0fkz%252Fimage.png%3Falt%3Dmedia%26token%3Ddd611c46-a8c0-48d4-8cf5-e84dcf787f3c&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=2ce6f85a&#x26;sv=2" alt=""><figcaption></figcaption></figure>

I keep my images in C:\Users\\_username_\OneDrive\GNS3, adapt to your own path. In that path, I create \iosvl2 and save the template there. The lecturer will supply an image, copy that image to this folder also. I am using the image file:

**vios\_l2-adventerprisek9-m.ssa.high\_iron\_20200929**

1. In GNS3, go to File->Import Appliance
2. Select the file we just downloaded and open.
3. You should be offered the option of installing to the server only, click next.
4. You will be asked which QEMU binary to use, go with the default.
5. I am now asked for required files, GNS3 is looking for the OS image. It gives me three options, but this will change with every update, adapt!

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252Fcqv3Bh0KMnX2LlE9Vo8a%252Fimage.png%3Falt%3Dmedia%26token%3D2ddb5440-84c8-4ac3-8bd1-75207019b4fd&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=992e9339&#x26;sv=2" alt=""><figcaption></figcaption></figure>

1. In this example, I am going to install an image ending 55.E so adapt to whatever versions you are using.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FlXd7m870tfgdKVuf2xWb%252Fimage.png%3Falt%3Dmedia%26token%3D2b41c443-4a71-4e30-9504-2be8ef3ec855&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=409837ed&#x26;sv=2" alt=""><figcaption></figcaption></figure>

GNS3 will take a few minutes to load the file.

1. Click Next to begin installing, GNS3 asks one more time if I would like to install it. I click Yes.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FFmEI9ejoRFE7OTC3iZnF%252Fimage.png%3Falt%3Dmedia%26token%3Ddd07816e-c094-4e13-be16-c13f03f1ea5f&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f7cd37f9&#x26;sv=2" alt=""><figcaption></figcaption></figure>

1. When finished, I get a password warning and then click finish.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252Fn2kAdyEmKoE0WzK1CpsD%252Fimage.png%3Falt%3Dmedia%26token%3D857168f9-2d19-4dc6-be41-70a9cc7c3d29&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=9542ad56&#x26;sv=2" alt=""><figcaption></figcaption></figure>

1. Let us see if we have the switch available! If I click on the switch toolbar (2 horizontal arrows).
2. I can see this switch is loaded.
3. I can now drag an instance of the switch into the workspace and begin to work with it.
4. If I double click on the switch instance, I can access its configuration dialogue.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FLkFsZgR1ZYbx34v4eTOp%252Fimage.png%3Falt%3Dmedia%26token%3Dbc0104b4-ec3e-4abe-b7d0-b07ae917437e&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=4dbbdbbd&#x26;sv=2" alt=""><figcaption></figcaption></figure>
