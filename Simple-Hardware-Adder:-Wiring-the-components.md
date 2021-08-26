## Summary

Now we'll use the custom components we created in the previous step and wire them all together in platform designer and make the necessary edits.

## Components we'll use

To complete our simple design, we'll use the following components:

 * **2 x Parallel IO 64 bit Output**: We'll use 2 instances of this component to map the inputs `a` and `b` to our simple adder.
 * **1 x Parallel IO 64 bit Input**: We'll use 1 instance of this component to map the output `sum` from our simple adder.
 * **Avalon-MM Pipeline Bridge**: We'll use this component from the IP Catalog for the following reasons:
   1. Convert the AXI HPS-to-FPGA bridge to an Avalon MM bridge.
   1. Specify the bus width as 64 bits.
