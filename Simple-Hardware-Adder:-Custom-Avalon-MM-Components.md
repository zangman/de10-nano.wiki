## Summary

Here we walk through the steps to create simple Avalon MM Components that will help us interface with our simple adder.

## Goal of the custom components

We want a way to write and read data to our simple adder. If you recall, the adder has only 3 ports - 2 inputs (`a` and `b`) and 1 output (`sum`). For this, we will create custom Input/Output (IO) components that will enable us to read them.

## IP Catalog

Hang on, this is so basic, surely there should be something readily available to help us do this? There is and that is where the IP Catalog comes in. This is what you see on the left hand side of Platform Designer. There are so many ready to use components that you can just drag and drop into your design.

Normally that's what you would use because they are tried and tested. In fact, there is one module that is designed for exactly this purpose and you may have seen other examples online using it. It's called the Parallel I/O peripheral and can be found as shown:

