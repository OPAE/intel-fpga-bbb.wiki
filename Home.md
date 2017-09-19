# Intel FPGA Basic Building Blocks (BBB) #

Basic Building Blocks (BBB) for Intel FPGAs is a suite of application building blocks and shims for transforming the CCI-P interface.

A set of slides containing an overview of the CCI-P interface and describing the importance of building blocks for constructing application-specific memories is available at [[cci-p-mpf-overview.pdf|https://01.org/sites/default/files/downloads/opae/cci-p-mpf-overview.pdf]].

## [[BBB_cci_mpf]] ##

**[[Memory Properties Factory (MPF)|BBB_cci_mpf]]**: MPF shims may be mixed and matched to add features to the base CCI-P memory interface. Features include: virtual memory, ordered read responses, read/write hazard detection, and masked (partial) writes.

## [[BBB_ccip_async]] ##

**[[CCI-P Async-shim (CCI-P ASYNC)|BBB_ccip_async]]**: A clock crossing shim, allowing users to attach slower-running accelerators to the CCI-P interface.

## BBB_ccip_mux ##

**CCI-P Multiplexer (CCI-P MUX)**: Allows multiple CCI-P compliant agents to share a single CCI-P interface.
 
These building blocks are implemented in SystemVerilog RTL and C or C++.

# [[Installation]] #

Some building blocks, such as the clock crossing shim, are pure hardware. Others, like MPF, include software that interacts with hardware. The [[installation guide|Installation]] covers compilation and installation of software libraries and the recommended mechanism for including BBB RTL in projects.

# [[Tutorial]] #

A tutorial on CCI-P and Basic Building Blocks (BBB) is in the top-level samples directory.
