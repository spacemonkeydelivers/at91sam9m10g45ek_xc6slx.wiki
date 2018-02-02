Here is a list of the features which FPGA driver should have:
- set EBI clock
- set EBI timings
- read and write data to the FPGA in a slow way(mmap)
- read and write data to the FPGA in a fast way(DMA)
- raise IRQ on the ARM from the FPGA