# Objectives

Typically, there are four things we might want to achieve using Cryptography.

* Confidentiality - to encrypt a message so only its intended recipient can understand it
* Authentication - the receiver of a message should be able to ascertain its origin.
* Integrity - the receiver of a message should be able to verify the message has not been changed in transit
* Non-repudiation - a sender should not be able to deny afterwards that the message was sent

When we use cryptography algorithms, we call the text we want to encode the plain text. We call the encoded text the cipher text. We have two strategies we can take regarding ciphers; we can keep their mechanism secret and restricted and rely on security through obscurity. This is frowned on by the community and historically, has led to weak ciphers. A better approach is to make everything about a cipher known and public and get as many people as possible in the academic and crypto community to try to find weaknesses.

[Pr](https://johnoraw.gitbook.io/z-and-p-theory/cryptography)
