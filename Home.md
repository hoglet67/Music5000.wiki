# Music 5000 FPGA Notes

# Register Description

The registers in the Music 5000 hardware are implemented as a 2048 byte block of memory, known as the Wave RAM. The Wave RAM interfaces to the BBC 1MHz Bus, and appears as eight 256 byte pages of memory that can be individually paged in to &FD00-&FDFF.

The Music 5000 is "addressed" by writing the value "0011BBBx" to the paging register at &FCFF.

| Bit | Description | 
|----------|----------------|
| Bit 7-4 | Write gate - must be 0011 for the registers to be paged in |
| Bit 3-1 | Selects one of eight pages of registers |
| Bit 0 | Unused |

If the top nibble is not "0011", writes to &FDxx will be ignored. This allows multiple devices to be connected in parallel.

In the original hardware, &FD00-&FDFF was write only. In the FPGA version, data can also be read back.

All functionality of the Music 5000 is controlled by writing to locations in the 2048 byte Wave RAM.

# Wave RAM

The Wave RAM serves two purposes

1. It stores wave definitions for 14 distinct waveforms. Each waveform is represented as 128 8-bit logarithmic samples (logarithmic because the Music 5000 uses a Companding DAC).

1. It stores control register definitions for each of the 16 voices. Each voice is made up of a pair of channels, and each channel is controlled by 8 separate registers.

The registers for a channel are organized as follows:



# References

The original schematic:
http://www.retro-kit.co.uk/user/custom/Acorn/3rdParty/Hybrid/documents/HybridTechnologyHTMusicSynthesiser-Schematic.pdf

A description of the operation from ETI (Electronics Today International):
http://www.colinfraser.com/m5000/m5-eti.htm
