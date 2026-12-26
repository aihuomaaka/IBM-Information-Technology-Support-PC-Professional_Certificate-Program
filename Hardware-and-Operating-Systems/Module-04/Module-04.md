# Internal Computer Components

### Motherboards (Mainboard)
A motherboard is the main printed circuit board (PCB) in computers and other expandable systems. Motherboards contain significant subsystems, such as the chip set's input/output and memory controllers, interface connectors, and other components integrated for general use. Motherboards allow communication among many crucial electronic components, such as the central processing unit (CPU) and memory. And motherboards also provide communication pathways for peripherals such as keyboards and other components.

### Chip Sets
A chip set is a set of electronic components in an integrated circuit that manage data flow among the processor, memory, and peripherals. A chip set has two parts, the northbridge and the southbridge, which manage communications among the CPU and other parts of the motherboard. A *northbridge chip*, or *host bridge*, is one of the two chips in the core logic chip set on a motherboard. Unlike the southbridge chip, the northbridge chip connects directly to the CPU via the front-side bus and performs high-performance tasks. The *southbridge chip* generally implements slower-performance tasks. It is usually not directly connected to the CPU.

### Bus
A bus is a high-speed internal connection embedded as printed circuits on the motherboard. A bus sends control signals and data among the CPU and other internal components. It is like the information superhighway of the computer. A *front-side bus* is a computer communication interface that carries data between the CPU and the memory controller hub, or the northbridge.

### Sockets
A socket is the array of pins and the securing mechanism that hold a processor in place and connect the processor to the motherboard. Socket pin connections differ depending on which generation of CPU your motherboard supports. Older sockets use a *pin grid array (PGA)* that uses short, stiff pins on the CPU that align with the holes on the socket. Newer motherboard sockets, called *land grid arrays (LGAs)*, have built-in pins and the CPUs have contact points on them.

### Power Connectors
A power connector is a device found on a motherboard that allows an electrical current to pass through it to provide power to a device. An ATX-style connector is one of the larger power connectors inside a computer. These connectors join the power supply to the motherboard.

### Central Processing Unit (CPU)
The Central Processing Unit (CPU) is a silicon chip in a special socket on the motherboard. CPUs contain billions of microscopic transistors on a single computer chip. These billions of transistors enable the computer calculations needed to run programs available in your system’s memory. A *32-bit CPU* is a processor architecture that can transfer 32 bits of data per clock cycle. It is a two-lane information highway. A *64-bit CPU* is comparable to a four-lane information highway, enabling twice the amount of data to move compared to a 32-bit CPU. 64-bit and 32-bit processors are found in laptops, workstations, and servers.


### Random-Access Memory (RAM) 
Random-access memory (RAM) temporarily stores working data and machine code. Because RAM is volatile, any data existing in RAM is lost when power is terminated. RAM is cold pluggable or cold swappable. Cold pluggable or cold swappable means that the hardware is off, or that the hardware is in a state of being without power. RAM speeds are measured in Megahertz (MHz), or millions of cycles per second. Currently, RAM speeds can range from 1333 MHz to speeds of 2133 MHz. RAM is available in several forms of varying speeds and storage capacities, depending on your type of motherboard and needs.

**Types of memory**
- <u>**Dynamic Random-Access Memory (DRAM):**</u> Stores each bit of data in a memory cell, usually consisting of a tiny capacitor and a transistor.
- <u>**Synchronous Dynamic Random-Access Memory (SDRAM):**</u> Is a form of DRAM semiconductor memory that can run faster than DRAM.
- <u>**Double Data Rate Synchronous Dynamic Random-Access Memory (DDR-SDRAM):**</u> Is faster than SDRAM because it fetches data twice per clock cycle.
- <u>**Double Data Rate 3 Synchronous Dynamic Random-Access Memory (DDR3-SDRAM):**</u> Is faster than DDR-SDRAM.
- <u>**Double Data Rate Fourth Generation (DDR4):**</u> Is a faster, more reliable replacement for DDR3-SDRAM that uses less power.
- <u>**Small Outline Dual Input Memory Module (SO-DIMM):**</u> chips are commonly used in notebooks since there is a lack of space. SO-DIMM slots take half the space of desktop slots, but they draw more power.

### Memory Slots
A memory slot holds a RAM stick in place on a computer’s motherboard. Only memory chips can fit into these dedicated slots. Depending on the motherboard, there will be two to four memory slots (sometimes more on high-end motherboards). The memory slots on the motherboard determine the type of RAM that’s compatible with a computer.

### Expansion Slots
Older machines used the original Peripheral Component Interconnect (PCI) expansion slots. Newer motherboards use PCI Express, known as PCIe. These slots hold expansion cards designed to provide additional features to a computer, such as enhanced sound, memory, high-end graphics, and network interfaces, which can be wired or wireless. The computer’s motherboard determines which additional capabilities are available based on the additional slots.

### Disk Controllers
The disk controller is the circuit that enables the CPU to communicate with a hard disk, floppy disk, or other kinds of disk drives. The *Integrated Drive Electronics (IDE*) disk controller was a standard created for communications between the CPU and hard drives in computers. An IDE controller exists as a small circuit board on the motherboard with chips that guide how the hard disk drive stores and accesses data. Most controllers include some memory that boosts hard drive performance.

### Basic Input Output System (BIOS)
The BIOS manages your computer’s exchange of inputs and outputs, mostly when you’re booting up your computer. Every computer has a BIOS preprogrammed into its motherboard. It is different than an operating system that can be installed, uninstalled, and updated long after you have bought the computer. When your computer is unplugged, the BIOS remains operational and relies on a battery for power. You can update a BIOS through a process called flashing. To do this, you’ll need the BIOS version number.

### Complementary Metal-Oxide Semiconductor (CMOS): Battery And Chip
A CMOS battery is a coin-sized battery, similar to a watch battery, that is installed on the motherboard to power the CMOS memory chip. The CMOS memory chip stores a computer’s hardware settings. Like all batteries, CMOS batteries expire. When the battery expires, the system clock resets, and you will need to replace the battery to restore the computer’s system time, date, and hardware settings.

### Internal Hard Drive Characteristics
Introduced by IBM in 1956, internal hard drives provide non-volatile, long-term data storage fast access time, and fast data transfer rates. Traditional hard drives contain a:
- Platter, or disk, with a magnetic surface where data is stored.
- The platter rotates on a spindle, which controls the speed of the platter’s spin.
- Metallic head floats just above the platter, where it can read and write magnetic data.
- The head is at the end of an actuator arm that positions the head to read or write data on the platter.

Together, the spindle, actuator arm, and head are controlled to read and write a specific task on the disk. Data that is read or to be written reaches the drive using a combination of power connectors, data connectors, jumpers, and other technologies that trigger the actuator arm. The actuator arm positions the head to read and write data from the disk. The power connector provides power to the hard drive. The data connector provides the connection to pass input and output to the drive. And in some cases, the drive can be configured with jumpers to enable specific types of settings.

### Integrated Drive Electronics (IDE) And Parallel Advanced Technology Attachment (PATA) Drives
IDE and PATA drives, originated in the 1980s and were popular until about 2003. The early ATA drives processed data at 33 megabits per second. Later ATA drives processed data at 133 megabits per second.

### Serial Advanced Technology Attachment (SATA) Drives
In 2003, SATA drives, which communicate using a serial cable and bus, advanced data processing to 1.5 gigabits per second, more than ten times faster than an ATA. Currently, SATA drives can process data at 6 gigabytes per second. SATA drives are available in multiple sizes, known as form factors. SATA drives still dominate today's desktop and laptop market. Each SATA port supports a single drive. Most desktop motherboards have at least four SATA ports.

### Small Computer System Interface (SCSI) Hard Drives
SCSI, pronounced "scuzzy" (SCSI) hard drives, were invented in 1986. SCSI drives were fast, working at 10,000 or 15,000 rotations per minute (RPM). At the time, SCSI drives accessed data much faster than standard ATA drives. SCSI drives began to be discontinued around 1994 and are no longer used.

### Solid-State Drives (SSDs)
SSDs, which store data on nonvolatile flash memory, were introduced in 1989. SSDs provide significantly more reliability and are faster than traditional drives. SSDs operate at speeds of 10 to 12 gigabytes per second. Speeds vary by manufacturer and form factor and SSD drive capacity ranges from about 120 gigabytes to 2 terabytes. SSDs cost more than equivalent SATA drives. However, SSDs provide significantly more reliability than traditional platter-style hard disk drives. SSDs are also available as external drives and hybrid hard drives. As part of a hybrid drive configuration, the SSD serves as a cache, and the SATA drive functions as the storage disk. Hybrid drives tend to operate slower than SSD drives.

### Optical Drives
Optical drives, which use *Compact Discs (CDs)*, and *Digital Versatile Discs (DVDs)*, were invented in the 1960s and came to market in 1992. These drives, like SSDs, provide nonvolatile storage. Optical drives use low-power laser beams to retrieve and write data, encoding data for storage onto the laser disk in tiny pits arranged in a spiral track on the disc's surface. CDs are suitable for small capacity storage up to 750 megabytes. DVD storage ranges from 4.7 gigabytes to 17.1 gigabytes. CDs and DVDs can be read-only or read-write compatible. CDs are single-sided, but DVDs can be either single or dual-sided. CDs are created using universal read/write formatting. DVD player formatting happens by region. Media providers can encode DVDs to match the players located in the regions where the content is licensed.

*Blu-ray Discs*, as media for movies and video games, provide high resolution and digital surround sound content. Blu-ray discs exist in single-sided formats from single layer up to quad-layer, storing 25 gigabytes per layer. Writable Blu-ray discs also exist in triple-layer 100 GB and quad-layer 128 GB formats. These require BD-XL compatible drives for writing and reading. Expansion slots, when available on the motherboard, are locations where you can add additional storage capabilities.

### Video Cards
A video card is either an expansion card in an empty slot on the motherboard or a chip built into a system’s motherboard. It allows the computer to send graphical information to a video display device such as a monitor, TV, or projector. A video card is alternatively known as a display adapter, graphics card, video adapter, video board, or video controller.

### Graphics Processing Unit (GPU)
A GPU is a specialised processor originally designed to accelerate graphics rendering. GPUs can process many pieces of data simultaneously, making them useful for machine learning, video editing, and gaming applications. Although GPUs are normally associated with the realistic graphics found in top-quality video games, several industries rely on their powerful processing capabilities.

### Audio Card
An audio card is also known as a sound card. It is an integrated circuit that generates an audio signal and sends it to a computer’s speakers. The sound card can accept an analogue sound (as from a microphone or audiotape) and convert it to digital data that can be stored in an audio file. Conversely, it can accept digitised audio signals (as from an audio file) and convert them to analogue signals that can be played on the computer’s speakers. On personal computers, the functions of a sound card are usually directly integrated into the motherboard. But for users who desire higher-quality audio, a sound card is a separate circuit board that is plugged into the motherboard.

### Musical Instrument Digital Interface (MIDI)
A MIDI controller is a simple way to sequence music and play virtual instruments on your PC. It works by sending MIDI data to a computer or synthesizer, which then interprets the signal and produces a sound. MIDI controllers are frequently used by musicians.

<br>

<details>
    There are other different monitor types that are used for special purposes. Graphical monitors are used for better graphics and come with a high-contrast display and unique colors. Gaming monitors are used for gaming purposes. Their resolution, size, and panel provide faster response time and speed. Touchscreen monitors provide you with a touchable on-screen experience. These monitors are commonly used for educational purposes, such as smartboards. High dynamic range (HDR) monitors revolve around improving contrast quality. Photographers mainly use these types of monitors to enhance picture quality.
    <summary> 
    Note On Display Monitors
    </summary>
</details>

<br>

### Network Interface Card (NIC)
A  NIC is a hardware component that provides a connection to a network (usually the internet). It is a circuit board installed in a computer that provides a dedicated network connection to the computer. The card receives network signals and translates them into data that the computer displays. Originally, network controllers were available only as expansion cards that could be plugged into a computer port, router, or USB device.

*Onboard NICs* are built into the motherboard. *Add-on NICs* fit into an open expansion slot on the motherboard. In terms of function, speed, and quality, there is no significant difference between the types of NICs. *Wireless NICs* rely on an antenna to communicate through radio frequency waves on a Wi-Fi connection. *Wired NICs* rely on an input jack and a wired LAN technology, such as fast Ethernet.

### Modems
On a basic level, a modem gives one access to the internet. From Wi-Fi routers to mobile devices, the components that make up your home network all speak different digital languages, but your modem is the translator. It translates the signals coming from your Internet Service Provider (ISP) into an internet connection for your Wi-Fi router to broadcast. Your router and ISP can not communicate directly because they speak different languages—or rather, they transmit different signal types. So the modem digitises those signals and sends the now usable signals to the router.

### System Cooling
Excessive heat can damage internal components. You should never operate a computer without ensuring there is a proper cooling system (air or liquid) installed. CPU coolers are designed to dissipate heat produced by the processor that sits at the heart of your PC. The fans, radiators, and other elements in these cooling components allow the accumulated heat energy to flow away from vital internal parts.

### Cooling Methods
*Passive cooling* slows the speed at which a component, such as the processor, is operating. *Active cooling* involves using powered fans instead. Fans in the computer case draw cool air through front vents and expel warm air through the back.

*Forced convection* is when the hot air around an object such as the CPU is moved away by a fan blowing air across a heat sink. Thermal paste and a baseplate rest between the water lock and CPU to help improve the heat transfer properties.

One approach to system cooling is to use a *heat sink*. This method dissipates warm air before it can harm components inside the computer.

*Liquid cooling* works very much like a radiator in your car or home. It is quieter and more efficient than using fans to cool your system. Liquid cooling circulates liquid through “water blocks” which rest on top of the chip that is being cooled. PCs used for high-end gaming and places where the ambient temperature is high, require augmented cooling measures. Liquid-based cooling methods help in these cases.