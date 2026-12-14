# Secondary Storage
In a computer, we normally divide up our memory into cache, primary storage and secondary storage. This is called the memory hierarchy and you should understand this before beginning these notes. Primary storage is electronic memory, colloquially called “RAM” for random access memory. This is a terrible name to use, in our documentation let’s keep calling it primary memory/storage. 

The characteristics of primary storage are that it is restricted in size, at time of writing a laptop may still ship with 4 or 8GB, a virtualisation server might ship with 384GB. Primary storage interfaces directly with the processor via a very fast memory bus. The fact that the CPU directly addresses primary storage will be our working definition for primary storage. 

To connect to disks, we have always had separate interfaces and standards. The concept of a local bus is that a bus for peripherals should be separate from the system busses of a computer, to allow each bus to operate at its optimum speed. There are many we could list which have come and gone over the past thirty years (ISA, EISA, VESA, PCI, AGP). These local buses then connected to special disk interfaces, which connect directly to the disk electronics. At each step along the way, the bus matches the limitations of the technology. Secondary storage in contrast tends to be slower, bigger and cheaper; at time of writing I can get a 1TB hard drive for under €50. Contemporary hard drives can be magnetic, electronic or a combination called hybrid. The standard for secondary storage since the 1990s has been the magnetic hard disk drive or HDD and it will remain so for the near future. However, Solid State Drives (SSDs) have rapidly developed. 

It is worthwhile at this point to consider the difference in throughput of each of the devices in the memory hierarchy, based on my old workstation.

- Cache on an i7 may have a throughput as high as 100 GB/s per core.
- DDR3-1866 has a maximum throughput (single channel) of 15 GB/s, DDR4-3200 has a throughput of 25GB/s.
- SSD technology typically has a 200-3000 MB/s throughput
- HDD varies greatly but typically has a 100-260 MB/s throughput for contiguous data
- NVMe connects directly to a PCI-e bus and is __much__ faster! 

After initial implementations, secondary storage has always used busses and command sets which have been specifically designed for drives, such as IDE/PATA, SCSI, SATA, SAS. These busses provide a throughput slower than that of primary memory, at time of writing, typically 6 Gb/s (600MB/s) although changes to the interface introduced with SATA 3.2 may allow for throughputs up to 2GB/s by connecting directly to PCIe. I really need to do some measurements on newer hardware! 

And that brings us to an interesting point. As secondary storage moves to the PCIe bus and PCIe lanes connect directly back to the processor, are we moving to the point where the distinction between primary and secondary storage may become blurred? Will the next definition I give for the distinction be, that primary storage is parallel connected and secondary storage is serial connected? As with so much in my notes, all of this will be out of date by the time it is written! Do some background reading to evaluate the current state of secondary storage.
