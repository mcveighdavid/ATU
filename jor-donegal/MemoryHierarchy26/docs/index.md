# Introduction

!!! abstract "The memory hierarchy"

Just about everything in life is a series of trade-offs between what things cost and how much of them we can have. That’s a good starting point when it comes to looking at the different part of a computer’s memory hierarchy. 

As time has gone by, computers have got more complex and we have multiple layers of memory, with different characteristics, different costs and speeds. Although this sounds unnecessarily complicated, it all does make sense and hopefully, by the end of these notes, you will understand why. 

When a processor does calculations it stores numbers in registers, crunches them through an ALU and stores the result in a register, normally called the accumulator. Registers are thus the smallest, scarcest, fastest and the most expensive storage per bit in a computer. We need a larger store of electronic memory which we can directly access form the processor at high speed. These are the characteristics of main memory. In undergraduate computer architecture courses, you will have seen how every processor has registers, busses and hardware to equip it to read and write from main memory. The main memory of a computer is often referred to as Random Access Memory or RAM. We need that memory to be fast, cheap and as large as possible. Very few computers ship with less than 4GB of memory at present, 8 or 16GB are more normal. To make this memory as dense as possible, it is very simple, normally consisting of a single transistor and a capacitor per bit. The capacitor is a bit like a leaky bucket; it loses charge over time and this kind of memory must be constantly refreshed. For this reason, we call this memory type Dynamic RAM or DRAM. We will look at DRAM in more detail in later notes. But DRAM is slow compared to a processor, so we may use faster static RAM or SRAM as a form of memory cache. But SRAM requires more transistors per byte and is thus more expensive and takes up more space and uses more power. 

With both forms of RAM, when we switch off the power, we lose the contents of memory; it is volatile. For non-volatile storage, we use magnetic media, tapes and magnetic hard disk drives (HDD). In more recent times, we use flash and solid-state drives (SSD). 

Madly complicated, an entire hierarchy of devices with different cost, performance and characteristics, all required to optimise for different purposes. It’s a pity we don’t have a single technology with the best characteristics of all of these; maybe that is around the corner. Do some reading regarding; 

- Phase-change memory (PCM) technologies like 3D XPoint
- Magneto-resistive random-access memory (MRAM)
- Ferroelectric RAM (FRAM) 

This is not science-fiction, the oldest computers I have worked with (PDP-8) used small doughnut shaped iron core to stores bits; core memory. Solid state, no moving parts, non-volatile, the perfect memory…except for size, cost and power usage.
