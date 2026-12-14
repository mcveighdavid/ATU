# Modes

In block encryption, if we just encrypt a block of data using something like AES, this is called electronic code book mode or ECB. The classic example below is from www.StackExchange.com. It can be seen that using the best known encryption in ECB mode, we get information leakage. It may not always be this obvious, but ECB mode will always leak and be susceptible to a rainbow tables attack or to brute forcing.

Stop now and do an Internet search for images relating to "AES" and "The Linux Penguin".

If we were to mix a bit of the block before with a bit of the block afterwards before we encode, this can eliminate the problem. There are different techniques for mixing and these are called _modes_.
