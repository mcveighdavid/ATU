# Main Memory and Cache
In the 1980s, we thought our earliest microprocessors were fast! And back then, we had DRAM main memory that was just as fast. In the early days of 32 bit computing and the 80386, memory and processor were matched in terms of performance. DRAM of that era had access times of around 60ns, or around 16 million times per second. Once processors got beyond 16MHz, main memory could no longer keep up. Modern DRAM is much faster, with figures of 9ns quoted since 2008.

There was a kind of memory with much better performance characteristics, Static RAM or SRAM. Static RAM is made of electronic flip-flops, which are very fast. As of 2012 figures quoted are around .45ns. The raw figures quoted are misleading, the world is more complicated than that. Don’t get overly hung up on actual numbers, assume SRAM is 10-20 times faster than DRAM and you won’t be far off. 

The problem with SRAM is that it is much more expensive per bit than DRAM, much larger on the silicon die. It was infeasible to create the main memory of a computer from SRAM, too expensive. The compromise is to use SRAM as a cache. 

The way we get around the problem is to have a very large, slow, cheap main memory using DRAM. We then have a much smaller fast expensive cache memory using SRAM. Most programmes run sequentially, one instruction following the other. When we have to read an instruction from memory, we could just as easily read a full kilobyte of instructions from main memory to cache. When we need the next instruction from memory, instead of making a slow call to main memory, we can make a call to the much faster cache memory. This is an instruction cache. 

Similarly, if we are going to operate on a piece of data, there is a really good chance that the next piece of data we are going to need is right beside the one we just used. We call this spatial locality. If we have previously used a piece of data, there is a high chance we will use it again. This is called temporal locality. The fact that we can prove both things to be statistically predictable gives us the ability to size and design our cache and the algorithms to decide how to operate it. This is a data cache.

When we look for an instruction in cache and it is there, great! We call that a cache-hit and it means that we are operating at maximum efficiency. If not, we have a big delay seeking the data from main memory. This process might be 1,000 times slower than getting the information from the cache. We call this a cache-miss.

<figure>
<img src = "https://jor-donegal.github.io/MemoryHierarchy26/images/fig1.png">
<figcaption>Fig 1. CPU-Z.</figcaption>
</figure>

A single physical processor may have multiple cores and there may be more than one physical processor. Typically, there will be a level 1 cache per core, half for instructions and half for data. There will then be a level 2 cache shared between the cores on a processor. Finally, there might be a level 3 cache shared between all of the processors. This arrangement is different in almost every computer to will examine! 

So far, we have; registers, three levels of cache and main memory. But all of these are volatile, once we switch off the power, everything is gone! 

Secondary memory has the next characteristics we need. Consider the ubiquitous magnetic hard disk drive or HDD. It is comparatively cheap and enormous compared to main memory; in 2018 a 1TB hard drive costed <€40. Comparing sustained data throughput, a hard disk is very slow.

- Cache on my old i7 may have a throughput as high as 1,000 GB/s
- DDR3-1866 has a maximum throughput 15 GB/s, most DRAM is significantly less
- Old HDD technology varies greatly but typically has a 100-260 MB/s throughput.