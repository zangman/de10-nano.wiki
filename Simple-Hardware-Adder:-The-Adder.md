## Summary

We need an adder that takes 2 numbers and returns the sum.

## Simple Adder module

This is as easy as can be. We're going to design a 64 bit adder. It will take 2 64 bit inputs and return a 64 bit output:

```systemverilog
module simple_adder(
  input logic [63:0] a,
  input logic [63:0] b,
  output logic [63:0] sum 
);
assign sum = a + b;

endmodule
```

Save this in a folder in your working directory:

```bash
cd $DEWD
mkdir -p ip/simple_adder
cd ip/simple_adder
vim simple_adder.sv
# Paste the code here and save
```