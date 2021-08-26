## Summary

Here I will walk you through a high level summary of the Avalon Memory Map. I would recommend you go through the detailed reference to learn more about it and the link is in the references at the end.

## Introduction to Buses

Buses are fundamental to all digital electronic systems. They ensure that data is communicated from one module to another reliably. There are several popular Bus interfaces available to use these days and each of them have their pros and cons. Bus interfaces may also have different variations within them for specific functionalities. A few of the popular buses are:

 * AXI AMBA Bus Interface - Owned and developed by ARM, this is used wherever ARM architectures are used whether they be hard-core (HPS) or soft-core (Ex: NIOS). This is pretty common with Xilinx boards as well.
 * Avalon Bus Interface - This is owned by Altera/Intel and is what we'll use here as well. There are several variations of this bus (streaming, burst, etc), but we'll only be concerning ourselves with the Memory Map.
 * Wishbone Bus - This is an open source Bus that is quite popular as there are no licensing costs involved to use it.

## Avalon Memory Map

The Avalon Memory Map is quite simple. Every port on every module on the FPGA fabric can be made available to the HPS via a virtual memory location. This means that if we want to pass some data to the FPGA from our HPS, all we have to do is write to a memory location in the HPS and the FPGA will just pick it up. But how do we interface with the Avalon Memory Map? Using the AXI Bridge in the HPS.

If you recall, when we were editing the HPS in platform designer, we had enabled the `HPS-to-FPGA interface` in the `AXI Bridges` section. These bridges are a part of the ARM core that is used in the HPS in the Cyclone V. This bridge is basically what enabled us to interface the HPS with the FPGA.

You may wonder why we're using AXI Bridges to interface with Avalon Bus and also how it works. ARM cores can only use AXI Bridges because that's what ARM own and licenses out. Platform Designer hides away the complexity of connecting it with the Avalon interface by automatically adding in an adaptor that converts AXI to Avalon. However, we need not worry about it here as this magic is hidden away from the user.

## References

 * [Avalon Memory Map Interface](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/manual/mnl_avalon_spec.pdf)