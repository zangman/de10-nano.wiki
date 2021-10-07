## Summary

We're going to talk a bit about the user experience and put together a simple Agent/Slave component that acts as the trigger for our Host/Master component that we're going to put together in the next section.

## User Experience

The end user experience in the first stage should be as follows:

 1. User boots up the device and logs into Linux on the HPS.
 1. User writes software which populates a number in a specific memory address which corresponds to the SDRAM.
 1. User then signals to the Avalon host component that the address is ready to be used.
 1. Host component then initiates the read transaction and makes the number available in the signal `out_data`.
 1. This signal is then wired to the LEDs on the de10-nano to confirm that the data has been received successfully.
