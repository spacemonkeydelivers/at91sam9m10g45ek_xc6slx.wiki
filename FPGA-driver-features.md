Here is a list of the features which FPGA driver should have:
- program FPGA
- set EBI clock
- set EBI timings
- read and write data to the FPGA in a slow way(mmap)
- read and write data to the FPGA in a fast way(DMA)
- raise IRQ on the ARM from the FPGA

Steps to program the FPGA from both kernelspace and userspace perspective:
- Open the FPGA device
- Set FPGA into programming state via ioctl
- Allocate temp buffer for the firmware storage
- Reset FPGA
- Upon every FPGA write operation write the passed data as a part of firmware to FPGA
- When the whole firmware is written change the state of FPGA to the programmed one

Steps to set EBI timings from both kernelspace and userspace perspective:
- Send the EBI timings structure from userspace to kernelspace via ioctl
- Read the current state of EBI timings and compare it with the ones which were passed 