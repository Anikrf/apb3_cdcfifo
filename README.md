# apb3_cdcfifo
This project is an APB3 slave with a clock domain crossing (CDC) FIFO loopback, written in SystemVerilog. Data written by the APB master moves from the 100 MHz PCLK domain to the 133 MHz loop_clk_i domain through an output FIFO. It then loops back through an input FIFO, where the master reads it again.

The design has three main parts:

apb3_slave_top: connects the register bank and the two FIFOs, implements the loopback and synchronizes reset into the loopback clock domain.
apb3_slave_regs: handles APB3 transfers through four registers. CTRL controls flush, STAT reports FIFO occupancy, DOUT sends data and DIN receives it.
adn_common_cdc_fifo: a 16-bit, 4-deep asynchronous FIFO, used once in each direction. It passes Gray-coded pointers through synchronizers between the two clocks.

The slave inserts wait states when a FIFO isn't ready. It returns PSLVERR for illegal accesses, for data access during flush, and after a 32-cycle timeout, so an empty read or full write can't hang the bus. Flush resets both FIFOs and is held for a minimum time.
