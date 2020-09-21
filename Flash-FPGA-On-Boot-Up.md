## Summary
Flashing the FPGA on boot up is a convenient way to have your design on the FPGA every time the board powers up. Here we will go through the steps to do it. Make sure you've followed the step to [modify the U-Boot to flash the FPGA](https://github.com/zangman/de10-nano/wiki/Building-the-Universal-Bootloader-(U-Boot)#part-1---customizing-the-bootloader-for-the-de10-nano), without this, it will not work.

## Steps
### Setting the MSEL pins
Make sure that all the pins are set to `ON` as shown in the image below:
![](images/msel_pins.png)