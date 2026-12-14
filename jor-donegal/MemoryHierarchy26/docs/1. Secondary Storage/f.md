# Solid State Media
In this context, Solid State refers to devices or components that do not have any moving parts. Solid-state electronics are based on the use of solid-state components like transistors, diodes, and integrated circuits, as opposed to older technologies like magnetic disk drives.

## SSDs
Drives have emerged without moving parts; these are Solid State Drives or SSDs.

We also have flash cards and USB keys, all of which use similar technology.

Original patents were filed for flash memory by Toshiba c.1981. They did not progress the technology and by 1988 Intel was probably the world leader. The original technology was the Electrically Erasable Programmable Read-only Memory or EEPROM which was used for storing BIOS and other firmware. EEPROMs required special equipment to re-programme, they were replaced by Flash which could be rewritten in-situ. Flash could be written to like DRAM, was non-volatile, but could not be rewritten without being erased first.

There are many kinds of technology which can be used to perform this function. Two common technologies are NAND Flash and NOR Flash. NOR flash is configured to write memory like DRAM, one byte at a time. NAND is normally configured like a hard disk and can be read and written to in blocks. In either case memory is stored as a two-dimensional array of transistors.

<figure>
<img src = "https://jor-donegal.github.io/MemoryHierarchy26/images/fig10.png">
<figcaption>Fig 10. Flash memory.</figcaption>
</figure>

A Flash memory cell is effectively a MOSFET transistor.

Charge is stored in a floating gate that is sandwiched between two insulating silicon dioxide layers that in turn are sandwiched between the control gate and the transistor base.

To program a gate, a voltage is applied to the control gate this attracts electrons upwards through the floating gate, which is completely isolated, trapping the electrons. When a cell is erased, it is set to a low-voltage state or “1”. Writing to the cell places a charge on the gate, setting it to “0”. Look up Fowler-Nordheim tunnelling.

## Performance
In many workloads, an important characteristic is the Input/output operations per second or IOPS. This could be considered the unit of Random Access.

With a magnetic hard drive (HDD) or tape, the data must be located which requires the read/write heads to move across the disk and for the disk to rotate to the correct sector. Although this is rapid, it is mechanical, and latency is high compared to any purely electronic medium. Many large applications require database access, which is characterised by many small reads, randomly distributed. This is the most difficult workload for an HDD to perform well. If you do the calculations on data transfer rates the result is surprisingly low transfer rates, ten of KB/s. I have measured HDD IOPS from 25 to around 200 IOPS.

SSDs are electronic memory, so they are (almost) truly random access. Reading or writing to any arbitrary sector has the same, minimal latency and the resulting IOPS values for small, random workloads are exceptionally good compared to HDDs. I have SSDs which deliver 100,000 IOPS

There are other advantages; low power usage, noise, power utilization and for portable applications, low susceptibility to physical shock.

The disadvantage is the cost per unit storage. SSDs remain a little more expensive than HDDs.

## Application and Deployment
CF cards were standard on many CISCO network devices and some professional camera equipment, but are now very outdated technology. SD cards are used in original Raspberry PIs and the Micro SD cards are used on modern PIs and mobile devices. An SD card will have a class number, normally a number shown in a circle. This is the speed class and for PI and similar use, a Class 10 card (10 MB/s) gives best performance. Do review [current speed classes](https://www.sdcard.org/developers/sd-standard-overview/speed-class/).

At time of writing, SSDs are much faster than HDDs and the warranty for both technologies is around the same. However, SSD is around ten times more expensive per GB than HDD. So where do we use one or the other? The best thinking now is that SSDs are good for operating systems and provide very fast load and response time. They are also ideal in laptops and rugged environments, were they are more rugged and can survive impacts better than HDDs. Where we need large storage, for example in data centres, file servers, database servers, etc. we may still use magnetic HDDs.

Laptops are almost all SSD now (2026).

These notes will need to be updated annually as this market is changing very quickly!

## Defragmentation
On a magnetic hard drive, performance for large file transfers is optimal if the file is contiguous; e.g. if the heads can read the file in sequence, one sector at a time. After many reads and writes, files can become fragmented, sectors randomly written in free space all over the disk. It is normal to defrag a magnetic hard disk, to make fragmented files contiguous. You never do this with an SSD, it is a true random-access device and you need to minimize writes.

Modern windows will detect that a drive is an SSD, the ATA Identify Device command reports an RPM of 1. It will automatically turn off auto-defragmentation. Be careful to do this manually with old operating systems. 

## Technology
The electronics of an SSD are complex but are presented to the host computer as a traditional hard drive, via an interface like SATA, SAS or NVMe/PCIe. The controller is a microprocessor, with its own firmware. There are a range of standard functions like reading, writing, erasing, error checking and correcting and encryption.

However, there are some special functions required because of the characteristics of the underlying technology; garbage collection, wear-levelling, TRIM, RAISE, over-provisioning.

### Wear Levelling
To erase the contents of the gate, a reverse voltage is applied. Unfortunately, these activities create physical wear on the gate and each gate has a finite number of program/erase cycles before it becomes unreliable, this is the write-endurance of the drive. Because of the finite nature of the SSD drives, SSD controllers are very intelligent and have unique functions. Wear levelling ensures that the cells on a flash drive are written to evenly, cell by cell, preventing one busy spot wearing out. Static wear-levelling may move unchanging data (like operating system files) so that their cells can be used by more frequently changing data.

### Design
At the largest level, the memory chip is the little black chip with many connectors!

The die is an individual unit within the chip which can execute commands and report status.

The die is divided into panes, which can carry out operations concurrently.

Each pane consists of blocks, the smallest unit which can be erased. The internal structure of a typical SSD has memory cells arranged in a 4kB page, pages are grouped into blocks, typically of 512kB/128 pages.

<figure>
<img src = "https://jor-donegal.github.io/MemoryHierarchy26/images/fig11.png">
<figcaption>Fig 11. SSD Physical.</figcaption>
</figure>

### Garbage Collection
NAND memory cannot be overwritten, cells must be erased before being written to again. The internal structure of a typical SSD has memory cells arranged in a page, typically 4kB. Most modern operating systems are aware of the need for partition alignment but be careful if using old OSs. Pages are grouped into blocks, typically of 512kB, or 128 pages. A write operation is to a single page, but an erase operation is to an entire block. To write a single page may require 127 pages to be read and 128 pages to be rewritten; this is called write amplification.

Actual erasure only takes place when the user wishes to re-write new data to the SSD, this requires the controller to do garbage collection while writing. 

When data is deleted, nothing is erased. The operating system uses the TRIM command to inform the SSD about data blocks which are not in use; the information is marked as stale or invalid. The controller can erase these blocks in the background leaving a bigger pool of available space.

<figure>
<img src = "https://jor-donegal.github.io/MemoryHierarchy26/images/fig12.avif">
<figcaption>Fig 12. fsutil output.</figcaption>
</figure>

The controller will not relocate data stored on these pages during garbage collection, lowering the overall number of writes.

### Over-provisioning
The tricks mentioned above require free space on the drive to perform Feng Shui! Enterprise drives are over-provisioned; that is, a 250GB drive might have 300GB of space, with the hidden space kept for house-keeping functions and in reserve to replace worn out cells. As a rough guide, ensure that you have 20% of unused space or over-provision space on any SSD.

### Hibernation
Hibernation is a function which suspends the contents of memory to disk. It is very good from a power utilization perspective, but it is very bad for SSDs.

## Capacity
One interesting way to store more data in a solid state storage is to store more than one bit per cell.

Enterprise drives will use Single Level Cells (SLCs)
- 1 bit stored per cell
- 2 voltage levels
- 100,000 P/E cycles

Consumer grade SSDs may use Multi-Level Cells or MLCs
- 2 bits per cell
- 4 voltage levels
- 3,000 P/E cycles

Triple-Level Cells or TLCs
- 3 bits per cell
- 8 voltage levels
- 1,000 P/E cycles

The denser technologies come at the cost of read/write performance and lifetime and reliability. Although the figures seem bad, especially for TLC drives, they are expected to provide a 10 years useful lifespan.



