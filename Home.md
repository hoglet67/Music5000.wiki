# Music 5000 FPGA Notes

# Register Description

The Music 5000 hardware interfaces to the BBC 1MHz Bus as banks of registers that are pages in to &FD00-&FDFF.

In the original hardware, &FD00-&FDFF was write only. In the FPGA version, data can also be read back.

Paging is controlled by a paging register at &FCFF that has the following definition:
