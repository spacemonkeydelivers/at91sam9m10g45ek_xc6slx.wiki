For the sake of ease of the debug we're going to implement a simple, but functional design for the FPGA to be able to test different primitives during our software development.

List of things we're want to check in this design:
- check that FPGA can be flashed
- check that FPGA has an input clock
- check that input clock has the expected frequency
- check that data can be written to the FPGA
- check that data can be read from the FPGA

For this purposes I suggest to have the following functionality in the design along with the base data interface:
- LED which is always powered on within the design
- 32 bit counter with LEDs attached to the top bits
- LED which is lighten up when a write to the particular address occurs
- read from specific address range returns low part of the address