# Functional Programming

This is an informal definition and description!&#x20;

As software projects grew and became more complex, it was necessary to introduce modularity. Functions have been used since the earliest days of computing, to encapsulate functionality.&#x20;

Many years ago, I was writing a big project to port some functionality from a minicomputer to a conventional PC. The minicomputer used a domain specific language (DSL) to send graphics primitives to an 8085 based CPU, which controlled a $30k printer. I was replacing the printer with a $2k PC. There were many commands in the DSL, the structure of the programme was to parse each command and its associated data. Each command had a single function associated with it, making the programme simple, clear and extensible.&#x20;

Roll on to 2021, when I was working on some marine robotics. My navigation instrument sends data in a serial stream and there are many sentence types (do some reading on the standard NMEA0183). The simplest way to write the code was to have a main loop to parse the sentences, and to use a function per sentence. Almost 30 years later, and the same approach was appropriate.&#x20;

With communications systems, we normally send a _frame check sequence_ (FCS) and this is typically a 32-bit _cyclical redundancy check_ (CRC). I wrote my first function to perform a CRC check in the 1980s! The one shown below is based on that, but was rewritten in Python in 2020. If I rewrite something this is often referred to as refactoring. Without agonizing about it, see if you can follow the code. The reason for a comment on every line is so I can remember why I did things: if I cannot figure out why I did things, no one else has a chance.

```
def validate_crc(nmea_full_sentence):
        try:
            # Remove any trailing line feed, if there
            sentence = nmea_full_sentence.strip('\n')
            # Remove a $ symbol, if its there
            sentence = sentence.lstrip('$')
            # The last two characters are the CRC, split by an '*' symbol
            nmea_data, checksum = sentence.split('*', 1)
            # XOR all values between $ and *
            calculated_checksum = self.calculate_crc(nmea_data)
            # Compare the calculated checksum with the numerical value of the extracted string
            if calculated_checksum == hex(int(checksum, 16)):
                return True
            else:
                return False
        except:
            return False

```

Many pythonistas will argue my style is wrong; comments should not be needed because there is only one way to do things correctly. Clearly, I do not have the intellect for this approach, I need the comments!

Functions give me reusable code, which I can cut and paste from project to project. I know the code works, so development is quick. I pass a sentence which looks like:

&#x20;$GNRMC,182706.00,A,5507.6410386,N,00727.7865349,W,0.245,335.48,160421,,,D\*6E&#x20;

My function returns **True** if the CRC is 6E, the same as that at the end of the sentence.&#x20;

Any other value returns false.

Formally, functional programming has a body of philosophy behind it and is way more complicated than the simple approach I take here. Feel free to read more deeply.
