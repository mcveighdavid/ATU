# Asymmetric Cryptography

Public Key Cryptography is a form of cryptography where the key to encode and the key to decode are separate; this is also called asymmetric cryptography. Another term commonly used is a trapdoor algorithm; this is an algorithm which if you know the result and the key, cannot be reversed. When you throw strawberries into a liquidiser, you get a smoothie. You can’t put the smoothie back into the liquidiser to make strawberries; that’s a trap door algorithm!

The characteristics of a public key algorithm are that it is computationally intensive; it uses considerable processing power to perform an encode or decode. It is therefore also relatively slow. Where this form of cryptography is really useful is where we need to set up a secure communication between two sites. We set up a communication by initially using public/private keys and we use the resulting secure channel to exchange symmetric keys (which are much less computational intensive) for the rest of the communication.

Let;

* E = Encipher
* D = Decipher
* Kpriv = Private Key
* Kpub = Public Key
* m=message plaintext
* c = cipher text

<figure><img src="https://johnoraw.gitbook.io/z-and-p-theory/~gitbook/image?url=https%3A%2F%2F3001632868-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F5vtmgrqsmV5kIaYjdSCK%252Fuploads%252FukpdSJKNzIS2lnGYB2EQ%252Fimage.png%3Falt%3Dmedia%26token%3Dd8644492-f801-47b1-82f8-db5516b29217&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=e3a0eb2a&#x26;sv=2" alt=""><figcaption></figcaption></figure>

The most typical form of public key cryptography is called RSA after Rivest, Shamir and Adleman, the original cryptographers \[2]. To this day RSA remains one of the major companies and conferences of the security industry. RSA is based on the notion that it is very hard to get the factors of a large number based on the multiplication of two large prime numbers.

Elliptical Curve Cryptography or ECC was developed more recently. This uses geometric curves in a finite bounded space as its basis. One of the main advantages of ECC is that it can provide the same level of security as RSA with much smaller key sizes. ECC is based on the difficulty of finding the discrete logarithm of an element of an elliptical curve from a publicly known base point. ECC has been mired in controversy due to the NSA’s apparent involvement with both NIST and ANSI. Reports suggest that the algorithm Dual\_EC\_DRBG was compromised by the NSA and that suspicion has been raised regarding the use of cryptographic libraries from RSA amongst others. Do some Internet research on this topic now. Evaluate and understand ECC before using it \[1].

Diffie-Hellman Key Exchange (often referred to as DH) is a technique for exchanging keys over a public network which is in common use \[3].

Perfect Forward Secrecy (PFS) is a property of the protocols discussed which ensures that the compromise of a key does not allow an eavesdropper to decrypt previous communications. This is achieved by generating a random secret key per sessions so that the compromise of one session cannot cascade to compromise others.
