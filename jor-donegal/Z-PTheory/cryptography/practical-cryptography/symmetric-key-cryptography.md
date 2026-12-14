# Symmetric Key Cryptography

Symmetric key cryptography uses the same key to encode the plaintext and decode the cipher test. This is also known as Single Key Encryption. If the same piece of data is encrypted by the same algorithm using 2 different keys, it will result in 2 completely different cipher texts. This method is adequate if the key is secret and the algorithm can’t be cracked. Cryptanalysis dependent on key length; the key needs to be of a sufficient length that the effort to crack exceeds the value of cracking the key. There is a particular algebra we use when describing cryptography.

Let;

* E = Encipher
* D = Decipher
* K = Secret key
* m= Plaintext
* c = Cipher text

We can use this terminology to create a model of the symmetric cipher approach.

<figure><img src="https://johnoraw.gitbook.io/z-and-p-theory/~gitbook/image?url=https%3A%2F%2F3001632868-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F5vtmgrqsmV5kIaYjdSCK%252Fuploads%252Fbky0Q2qdkSdJLtZztxRQ%252Fimage.png%3Falt%3Dmedia%26token%3D790c848d-4dff-4158-961b-49aea3d78846&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=a574cfca&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Most forms of symmetric cryptography are computationally easy and fast and can also be easily implemented in hardware. The big issue with this form of cryptography is key management. Imagine the case where there are X entities communicating privately. Separate keys need to be used for each pair of communicators. Each entity must link to x-1 other entities, we end up needing x(x-1) keys. This does not scale and the problem is actually worse, as a key needs a finite lifetime before being replaced. This can create logistical nightmare. Do an Internet search and take a look at the document NISTIR 7956 to get some idea of the complexities of key management.

In practical encryption schemes we do all the bulk encryption using symmetric algorithms but we use other techniques to set up the communications and do key exchange. Where we want to encrypt a block of text, we call the algorithm a block cipher; every block of plaintext is enciphered to a block of ciphertext. As block sizes are fixed, padding may need to be used to ensure the plaintext is of the correct length. Typically, we see the standards DES, 3DES and AES used, although I strongly feel we should not use anything older than AES right now. Look up these standards in an Internet search and understand their currency.

Where we have a stream of data occurring, we use a different algorithm called a stream cipher. This processes input elements continuously one element at a time, producing one output element for each input element. Plaintext is XOR’d with an identical amount of output from a cryptographic pseudo-random number generator. Typically, we see standards like those ratified by the eStream Project, RC4 and AES-GCM, look up these standards in an Internet search and understand their currency; hint RC4 has been deprecated for modern systems!
