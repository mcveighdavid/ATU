# The Memory Heirarchy
Once again, in computer design, we use each level of the hierarchy in an appropriate way. Hard disks are used for non-volatile storage; when the power is switched off, the data persists. Although the HDD is much slower than main memory, it is fast enough to be used for paging virtual memory. We can break up the main memory which processes use into pages of fixed size (typically 4KB) and we can swap these out to hard drives where they are little used. Swap space can allow the processor to utilize much more memory than it has and if the swapping algorithm is good, there is almost no performance impact. We will look in more detail at hard drives in later notes.

<figure>
<img src = "https://jor-donegal.github.io/MemoryHierarchy26/images/fig2.avif">
<figcaption>Fig 2. The Memory Heirarchy.</figcaption>
</figure>

If all this seems madly complex, it is! The only reason we have this architecture is that we do not have a single type of memory which has optimal characteristics. That will not always be the case. Intel Optane has many of the most desirable characteristics and with a nVME interface, also has speed. And there are many other types emerging.

# Memory Technology
I deal with memory technology in detail in the Hybrid Cloud Technology module. If you are not taking that module, let me know.