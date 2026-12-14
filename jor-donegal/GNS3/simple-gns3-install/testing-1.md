# Testing 1

You have GNS3 working, its time to test some simple configuration.

Open GNS3 and click on **File->New Blank Project** and create a test project. Call it **SimpleSwitch** and save it, we will need it again in a future session.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FxNFF63qf5NgeLrAJo6cV%252Fimage.png%3Falt%3Dmedia%26token%3D15f791d0-47f1-44dd-b9cb-37f2433783b1&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=a5cd5eaf&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Select **Switches** (the two horizontal arrows), then drag an ethernet switch to the worksheet.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FVQxySnN8ugcDVErMAbpC%252Fimage.png%3Falt%3Dmedia%26token%3D58b8294d-d81a-4fcd-95c3-d7fbd45e8dc9&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=306eb273&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Click on **End Devices** and then drag two VPCS to the worksheet. These are very basic PC emulators which can be used for simple testing.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252F2XqbjXrGPQW9Jlt3l7tL%252Fimage.png%3Falt%3Dmedia%26token%3D465e030e-e62d-40de-b3a2-27c74c4d99ac&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=b87c0644&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Click on **Links**, it will show a red X symbol. Then click on a VPC and select Ethernet0. Connect it to the switch, use any ports.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FRfpR7t6DZlRbjyBP2npW%252Fimage.png%3Falt%3Dmedia%26token%3D9a5210dc-5027-4a22-87eb-cc49fe417a43&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=3cf64236&#x26;sv=2" alt=""><figcaption></figcaption></figure>

It is useful to show interface labels for complex configurations (fourth button from the left) in the ribbon.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252F2PHsbAVk6QMeqqppAUjl%252Fimage.png%3Falt%3Dmedia%26token%3D968fdc9c-9fba-47d3-ac42-b468eb06cc79&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=544d19d0&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Right click on each PC and click Start. The interface will come up and you should see green lights!

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252Fukwt9doMJxXwfo1NvhHf%252Fimage.png%3Falt%3Dmedia%26token%3Deed77ac3-a57e-4296-a176-cd60356f7091&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=b9899571&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Right click each PC and open the Console. We need this to configure the basic IP address. I typed **ip 192.168.1.1** and GNS3 checked for a duplicate IP address, assumed class c subnet mask, and configured the PC.

I did the same for PC-2 giving it an IP address of 192.168.1.2.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FIPUH0ZuaMvDvGwrXHkql%252Fimage.png%3Falt%3Dmedia%26token%3D178c28ee-0736-4c95-974a-e32d0d358c7b&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=dbe81e2f&#x26;sv=2" alt=""><figcaption></figcaption></figure>

I then did a ping between the two devices to verify connectivity. Working network!

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FROllAHYNNrhrHlpkZKUA%252Fimage.png%3Falt%3Dmedia%26token%3Da19a5fab-d9ef-4b31-902d-a2815a7993fb&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=ba44a6a9&#x26;sv=2" alt=""><figcaption></figcaption></figure>

At the console of each PC, type **save**, you must manually save any device.

Right-click on each device and change symbols to whatever looks good to you.

Go to **View->Snap to Grid** to clean up your diagram. You can also show the grid to get a better idea of how you can lay out your devices.
