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

|-------------------|----------------|
| Channel Base + 0  | Frequency Lo   |
| Channel Base + 1  | Frequency Med  |
| Channel Base + 2  | Frequency Hi   |
| Channel Base + 3  | unused - wave access timeslot  |
| Channel Base + 4  | unused - process accces timeslot  |
| Channel Base + 5  | Waveform       |
| Channel Base + 6  | Amplitude      |
| Channel Base + 7  | Control        |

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

The register is unused, because at this time the Wave RAM is performing waveform lookup cycle.

## Unused Register

* Beeb Address: Channel Base + 4
* Hardware Pipeline Address: S1

The register is unused, because at this time the Wave RAM is performing processor access cycle.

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

# Memory Map Summary

| Bank | Address | Function             |
|------|---------|----------------------|
| 0    | &00-&7F | Wave 0 Definition    |
| 0    | &80-&8F | Wave 1 Definition    |
| 1    | &00-&7F | Wave 2 Definition    |
| 1    | &80-&8F | Wave 3 Definition    |
| 2    | &00-&7F | Wave 4 Definition    |
| 2    | &80-&8F | Wave 5 Definition    |
| 3    | &00-&7F | Wave 6 Definition    |
| 3    | &80-&8F | Wave 7 Definition    |
| 4    | &00-&7F | Wave 8 Definition    |
| 4    | &80-&8F | Wave 9 Definition    |
| 5    | &00-&7F | Wave 10 Definition   |
| 5    | &80-&8F | Wave 11 Definition   |
| 6    | &00-&7F | Wave 12 Definition   |
| 6    | &80-&8F | Wave 13 Definition   |
| 7    | &00-&07 | Channel 0 Registers  |
| 7    | &08-&0F | Channel 1 Registers  |
| 7    | &10-&17 | Channel 2 Registers  |
| 7    | &18-&1F | Channel 3 Registers  |
| 7    | &20-&27 | Channel 4 Registers  |
| 7    | &28-&2F | Channel 5 Registers  |
| 7    | &30-&37 | Channel 6 Registers  |
| 7    | &38-&3F | Channel 7 Registers  |
| 7    | &40-&47 | Channel 8 Registers  |
| 7    | &48-&4F | Channel 9 Registers  |
| 7    | &50-&57 | Channel 10 Registers |
| 7    | &58-&5F | Channel 11 Registers |
| 7    | &60-&67 | Channel 12 Registers |
| 7    | &68-&6F | Channel 13 Registers |
| 7    | &70-&77 | Channel 14 Registers |
| 7    | &78-&7F | Channel 15 Registers |
| 7    | &80-&87 | Channel 0 Registers (alternative set)  |
| 7    | &88-&8F | Channel 1 Registers (alternative set)  |
| 7    | &90-&97 | Channel 2 Registers (alternative set)  |
| 7    | &98-&9F | Channel 3 Registers (alternative set)  |
| 7    | &A0-&A7 | Channel 4 Registers (alternative set)  |
| 7    | &A8-&AF | Channel 5 Registers (alternative set)  |
| 7    | &B0-&B7 | Channel 6 Registers (alternative set)  |
| 7    | &B8-&BF | Channel 7 Registers (alternative set)  |
| 7    | &C0-&C7 | Channel 8 Registers (alternative set)  |
| 7    | &C8-&CF | Channel 9 Registers (alternative set)  |
| 7    | &D0-&D7 | Channel 10 Registers (alternative set) |
| 7    | &D8-&DF | Channel 11 Registers (alternative set) |
| 7    | &E0-&E7 | Channel 12 Registers (alternative set) |
| 7    | &E8-&EF | Channel 13 Registers (alternative set) |
| 7    | &F0-&F7 | Channel 14 Registers (alternative set) |
| 7    | &F8-&FF | Channel 15 Registers (alternative set) |

# References

The original schematic:
http://www.retro-kit.co.uk/user/custom/Acorn/3rdParty/Hybrid/documents/HybridTechnologyHTMusicSynthesiser-Schematic.pdf

A description of the operation from ETI (Electronics Today International):
http://www.colinfraser.com/m5000/m5-eti.htm