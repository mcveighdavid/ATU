# Securing Passwords

Configure password encryption on the switch using the global configuration command.

Copy

```
service password-encryption
```

Do a **show run** to validate your work. What do you notice about the passwords you have typed in, what has changed? Are they more secure? How secure? Is this adequate?

Next, configure the password for privileged mode access as "MyPassword". The password must be md5 encrypted.

Copy

```
enable secret MyPassword
```

Do a **show run** to validate your work. What do you notice about the enable password? Is this more secure? How secure? Is this adequate?

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3809111052-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FxRpMyC8oFVYcAd6lVljo%252Fuploads%252FooW9lpvX4fBJ6q2IKmvO%252Fimage.png%3Falt%3Dmedia%26token%3De1df8b20-199e-4d91-9ca4-a136efe02399&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=20a69c7b&#x26;sv=2" alt=""><figcaption></figcaption></figure>

The command **service password-encryption** uses weak cryptography (Vigenere Cipher) and is trivial to crack. Any type 7 password can be [cracked in seconds](https://pen-testing.sans.org/resources/papers/gcih/cisco-ios-type-7-password-vulnerability-100566).

Type **enable secret ?** and review the output.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3809111052-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FxRpMyC8oFVYcAd6lVljo%252Fuploads%252FfpLEXRqzvKs9hXz775ix%252Fimage.png%3Falt%3Dmedia%26token%3D6ba7b380-fd60-4032-a3fa-2fc4d99cada0&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=7dc235cb&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Everyone in the class has used the same password. Compare your MD5 hashed password with the person next to you. Despite the plaintext being the same, the hashed values are not.

Spend a few minutes on an Internet search and try to figure out why (hint: look at the $ symbols in the encrypted password and look up the term _salt_).

MD5 is deprecated, this is also hackable!

In a modern system, you need to use a more secure algorithm. Type 8 (PBKDF2) looks good to me, do some background reading on _key derivation functions_.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3809111052-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FxRpMyC8oFVYcAd6lVljo%252Fuploads%252FwNqiN86dujjxZci8EOe2%252Fimage.png%3Falt%3Dmedia%26token%3D436ae194-8192-485d-bf40-4dc32158dc28&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=cd152217&#x26;sv=2" alt=""><figcaption></figcaption></figure>

If I do a show run, I can verify the new hashed password.

### Protecting Passwords <a href="#protecting-passwords" id="protecting-passwords"></a>

Any device which can be managed from the network can be attacked from the network. To protect a device from brute force attack, we introduce restrictions on failed login attempts and we will log these attempts.

Use the command **login block-for 60 attempts 3 within 30** to prevent brute force attacks, this will only exist in certain switches and routers and with certain code loads and may not work in Packet Tracer.

It seems to work on IOSvL2.

You can also restrict logins via access lists, check the command **login quite-mode**.

You can log both successful and unsuccessful logins using **login on-success** and **login on-failure**.

### Finally <a href="#finally" id="finally"></a>

Save your work and exit, you can then shut down GNS3.
