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

# Memory Map Summary

| Bank | &FCFF | &FDxx Address | Function             |
|------|-------|---------------|----------------------|
| 0    | &30   | &00-&7F | Wave 0 Definition    |
| 0    | &30   | &80-&8F | Wave 1 Definition    |
| 1    | &32   | &00-&7F | Wave 2 Definition    |
| 1    | &32   | &80-&8F | Wave 3 Definition    |
| 2    | &34   | &00-&7F | Wave 4 Definition    |
| 2    | &34   | &80-&8F | Wave 5 Definition    |
| 3    | &36   | &00-&7F | Wave 6 Definition    |
| 3    | &36   | &80-&8F | Wave 7 Definition    |
| 4    | &38   | &00-&7F | Wave 8 Definition    |
| 4    | &38   | &80-&8F | Wave 9 Definition    |
| 5    | &3A   | &00-&7F | Wave 10 Definition   |
| 5    | &3A   | &80-&8F | Wave 11 Definition   |
| 6    | &3C   | &00-&7F | Wave 12 Definition   |
| 6    | &3C   | &80-&8F | Wave 13 Definition   |
| 7    | &3E   | &00-&0F | Channel Frequency Lo Registers  |
| 7    | &3E   | &10-&1F | Channel Frequency Mid Registers  |
| 7    | &3E   | &20-&2F | Channel Frequency Hi Registers  |
| 7    | &3E   | &30-&4F | Unused  |
| 7    | &3E   | &50-&5F | Channel Waveform Registers  |
| 7    | &3E   | &60-&6F | Channel Amplitude Registers  |
| 7    | &3E   | &70-&7F | Channel Control Registers  |
| 7    | &3E   | &80-&8F | Channel Frequency Lo Registers (Alternative) |
| 7    | &3E   | &90-&9F | Channel Frequency Mid Registers (Alternative) |
| 7    | &3E   | &A0-&AF | Channel Frequency Hi Registers (Alternative) |
| 7    | &3E   | &B0-&CF | Unused  |
| 7    | &3E   | &D0-&DF | Channel Waveform Registers (Alternative) |
| 7    | &3E   | &E0-&EF | Channel Amplitude Registers (Alternative) |
| 7    | &3E   | &F0-&FF | Channel Control Registers (Alternative) |

Note: The layout of the channel registers is driven from a re-ordering of the WaveRAM address bus bits when accessed by the Music FPGA controller:
* "111" & index & addr(0) & addr(2) & addr(1) & addr(3) & addr(6) & addr(5) & addr(4);

I'm not 100% sure I have this worked out correctly!

# Wave RAM Details

The Wave RAM serves two purposes

1. It stores Wave Definitions for 14 distinct waveforms. Each waveform is represented as 128 8-bit logarithmic samples (logarithmic because the Music 5000 uses a Companding DAC).

1. It stores control register definitions for each of the 16 voices. Each voice is made up of a pair of channels, and each channel is controlled by 8 separate registers.

## Wave Definitions

TODO: Add diagrams of standard waveforms

## Channel Definitions

The registers for a channel are organized as follows:

| Register Offset   | Name           |   
|-------------------|----------------|
| &00  | Frequency Lo   |
| &10  | Frequency Med  |
| &20  | Frequency Hi   |
| &30  | unused - wave access timeslot  |
| &40  | unused - process accces timeslot  |
| &50  | Waveform       |
| &60  | Amplitude      |
| &70  | Control        |

## Frequency Register (Lo Byte)

* Beeb Address: Channel Base + 0
* Hardware Pipeline Address: S0

| Bit | Description | 
|----------|----------------|
| Bits 7-0 | Bits 7-0 of 24-bit Frequency |

## Frequency Register (Mid Byte)

* Beeb Address: Channel Base + 1
* Hardware Pipeline Address: S2

| Bit | Description | 
|----------|----------------|
| Bits 7-0 | Bits 15-8 of 24-bit Frequency |

## Frequency Register (Hi Byte)

* Beeb Address: Channel Base + 2
* Hardware Pipeline Address: S4

| Bit | Description | 
|----------|----------------|
| Bits 7-0 | Bits 23-16 of 24-bit Frequency |

## Unused Register

* Beeb Address: Channel Base + 3
* Hardware Pipeline Address: S6

The register is unused because at this time the Wave RAM is performing waveform lookup cycle.

## Unused Register

* Beeb Address: Channel Base + 4
* Hardware Pipeline Address: S1

The register is unused because at this time the Wave RAM is performing processor access cycle.

## Waveform Register

* Beeb Address: Channel Base + 5
* Hardware Pipeline Address: S3

| Bit | Description | 
|----------|----------------|
| Bits 7-4 | Selects Waveform Number |
| Bits 3-0 | Unused |

## Amplitude Register

* Beeb Address: Channel Base + 6
* Hardware Pipeline Address: S5

| Bit | Description | 
|----------|----------------|
| Bits 7-0 | Log Amplitude for the Channel |

## Control Register

* Beeb Address: Channel Base + 7
* Hardware Pipeline Address: S7

| Bit | Description | 
|----------|----------------|
| Bit 5 | Unknown function |
| Bit 4 | Invert |
| Bits 3-0 | Stereo Position |


# References

The original schematic:
http://www.retro-kit.co.uk/user/custom/Acorn/3rdParty/Hybrid/documents/HybridTechnologyHTMusicSynthesiser-Schematic.pdf

A description of the operation from ETI (Electronics Today International):
http://www.colinfraser.com/m5000/m5-eti.htm