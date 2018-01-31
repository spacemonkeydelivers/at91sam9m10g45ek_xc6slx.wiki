For this particular board FPGA is connected via **SMC**(Static Memory Controller) interface. It consists of:
- cs0, cs1 signals 
- read strobe
- write strobe
- data bus 16 bits width [15:0]
- address bus 25 bits width [24:0]
- input master clock from ARM processor
<put a nice picture here>

Despite the fact original design of at91sam9m10 reserves up to 256Mb per chip-select pin, in this design we have only 25 pins, which is 32Mb.
Also keep in mind that for 16 bit width of data bus, LSB of the address is going to be zero.

<put a link or picture to the sample of read/write via EBI>

For convenience purposes we're going to add some extra pins to ease interaction between ARM and FPGA:
- pin to raise interrupt in ARM
- pin to raise interrupt in FPGA(that one is questionable)