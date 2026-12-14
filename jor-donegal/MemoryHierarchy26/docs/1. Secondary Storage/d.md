# Magnetic Media
Secondary storage in the 1970 used floppy disks. These were flexible disks of plastic covered by metal oxide and they came in protective plastic pouches. A minicomputer of the 1970s might boot off one of these and have a second one for data. A magnetic read/write head sits just above the spinning disk. The head can be envisaged as a soft iron (or similar) core surrounded by a wire coil. To write, the core is energised creating a magnetic field. To read, the head passes over a magnetic domain on the disk, the magnetic field inducing a tiny current in the coil. When the head is stationary over a point on the disk, it can read or write a single circular track around the disk.

<figure>
<img src = "https://jor-donegal.github.io/MemoryHierarchy26/images/fig3.avif">
<figcaption>Fig 3. Disk topology and terms.</figcaption>
</figure>

The original disk format was 8 inches (drive technology was developed in America and even to recent times, we have specifications in inches). Data is written and read from disks in blocks rather than one bit at a time; these blocks are called sectors. For almost all the history of disk media, the standard sector size has been 512 bytes; however, since 2010, sector sizes of 4096 bytes have become standard. In addition to the data, there will be some timing frames and some error checking and recovery bytes. Calculations are straightforward;

<figure>
<img src = "https://jor-donegal.github.io/MemoryHierarchy26/images/eq1.png">
<figcaption>Eq 1. Simple disk capacity.</figcaption>
</figure>

The next big move forward was to put a read/write head above and below the disk giving us dual sided floppy disks. The calculation is the same as before, but with double the capacity. Floppy disk capacity improved then with time, the typical capacity at the end of their heyday was 1.44mb/s and proprietary formats went much higher.

<figure>
<img src = "https://jor-donegal.github.io/MemoryHierarchy26/images/fig4.avif">
<figcaption>Fig 4. 8" Disk.</figcaption>
</figure>

