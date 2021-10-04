## Summary

This is a follow up to the [Primer on Avalon MM](https://github.com/zangman/de10-nano/wiki/Simple-Hardware-Adder:-Primer-on-Avalon-Memory-Map-Interface). If you haven't read that, please take a quick scan and then continue on this page. Here we talk a little bit about the different types of Avalon MM transactions.

## Avalon MM Transactions

Avalon is a fairly comprehensive bus architecture. The kinds of transactions that one can do with Avalon are wide and varied. As you try to get more efficient with your transactions (Ex: get more throughput), the complexity of the transaction increases. The complexity also increases if you are writing a Host (Master) component versus an Agent (Slave) component. While an agent just has to respond to whatever responses are being made by a host, the host on the other hand has to not only respond to the agent's responses but also manage the bus to make sure the agent receives the instructions correctly.

In the [Simple Hardware Adder](https://github.com/zangman/de10-nano/wiki/Simple-Hardware-Adder:-Custom-Avalon-MM-Components) we had created agent components. This was because there was already a host provided by the HPS-FPGA bridge. But for the SDRAM controller, since there is no host, we will need to develop our own host component.

But before that, let's walk through a few simple transaction types with commonly used signals. The content below is mostly sourced from this [9 minute video](https://www.youtube.com/watch?v=8GAqT3nzHeQ). I strongly recommend watching this one, it was a lightbulb moment for me.

### Simple Avalon MM Read/Write

For a component that wishes to read, the absolute minimum signal needed to be compliant with Avalon bus specs is `readdata`.

For a component that wishes to write, the absolute minimum signals needed are `write` and `writedata`.

The direction in which information flows decides which side needs to be the agent and which side the host. `readdata` always flows from the agent to the host. `writedata` always flows from the host to the agent.

As an example, if we were to have a minimal host component that reads data from a slave, the minimum requirements are as shown below:

![](images/avalon_mm_simplest_read.png)



### Avalon MM Pipelined Read/Write

### Avalon MM Burst Read/Write

