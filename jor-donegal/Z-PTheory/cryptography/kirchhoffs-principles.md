# Kirchhoff's principles

One of the interesting sets of principles about cryptography goes back to Auguste Kirchhoff in the 19th century.

“_A cryptosystem should be secure even if everything about the system, except the key, is public knowledge”_.

Six principles of cryptography are normally attributed to Kirchhoff, take the time to find what they are and understand them. You can find the original paper online, if your grasp of French is sufficient.

There are some underlying assumptions which apply to all cryptographic schemes. Almost all encryption schemes are breakable, given the resources so we try to ensure that the effort required to break a key must exceed the value of the data which will be exposed. Properly designed, the time required to break a key must exceed all reasonable expectation of computing power and time which is available for the foreseeable future.

There is an approach which breaks these assumptions. If we produce a unique transcription sheet for every encoding job, where every character is uniquely encoded, this is a one-time pad. This encryption is unconditionally secure.
