# Building Embedded Linux
## Summary
We will look into building a fully functional embedded linux OS for the DE10-Nano. There are several images available online, but what's the fun in that eh? :smile: It's more fun to build our own linux OS from scratch. What's more, once you go through this guide, you will realize that it's not that hard and you can choose your own flavour of linux, as long as it support for ARM devices. In our case, we'll be building it for Debian.

## Steps
There are a few steps we need to go through to build a working embedded linux OS:

 * **Device ROM** - Every embedded device, including the DE10-Nano, has some instructions that get executed as soon as the device gets powered on. These instructions point the device to read the preloader binary from a specific storage location such as SD Card, eMMC etc. There's nothing for us to do here, it's a ROM.
 * **Preloader** - The preloader is a binary that is provided by the manufacturer which in our case is Intel/Altera. This does some basic setup before it hands over to the Bootloader. In our case, we'll have the Preloader combined with the bootloader.
 * **Bootloader** - The bootloader does some hardware initialization before it hands over to the Kernel to initialize the OS.
 * **Kernel** - The kernel is the heart of the OS and contains all the information about the hardware on the board.
 * **RootFS** - The root filesystem is the location where we work and write programs etc.