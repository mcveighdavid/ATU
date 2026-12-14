# Hash Functions

The term hash originated in IBM, c.1953 and as an Americanism, means to “chop and mix”. In cryptography, it is a procedure that takes a block of data and returns a hash value which is unique for that block. A hash function will always return the same hash for a given data block but will never return the same hash for two different data blocks. If it is possible to find two blocks which can return the same hash, this is called a collision; if this is achievable, the algorithm is defunct. Any change to the data will always change the hash value.

Hash functions are used for digital signatures, evidence and forensics. They can also be used as indexes and for finding duplicates in databases.

It is possible to sign a message using a hash without encrypting the message. If you generate a hash of a document and separately forward the hash, a reader can verify that they have the original message, unaltered. This hash is called a message digest.

Typical hash functions include SHA-1, 2, 3 as well as MD4,5. Do an Internet search now to see which hash functions are current and which have been deprecated.

As usual, we may combine hash functions with other forms of encryption to get a particular solution. Consider a digitally signed, unencrypted message.

<figure><img src="https://johnoraw.gitbook.io/z-and-p-theory/~gitbook/image?url=https%3A%2F%2F3001632868-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F5vtmgrqsmV5kIaYjdSCK%252Fuploads%252FhLyunyUfo51Ws0fCcQju%252Fimage.png%3Falt%3Dmedia%26token%3D54a6662d-879c-4714-91f6-3343ab1b9fcc&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=dea1f854&#x26;sv=2" alt=""><figcaption></figcaption></figure>

I generate a unique hash of the message and then sign the hash with my private key. Anybody else can decrypt the hash with my public key, but that proves the message originated with me. If the hash is the same as that generated from the message, then the message has not been tampered with.
