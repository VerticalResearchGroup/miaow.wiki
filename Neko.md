**TODO: ADD COMMAND REGISTER TABLE AND ADDITIONAL BOOTSTRAPPING DOCUMENTATION**
### Background
As part of demonstrating the basic soundness and correctness of MIAOW's design, it was implemented onto a Virtex7 FPGA using the VC707 evaluation board. This variation is dubbed Neko and the following is a guide to bootstrapping and using it.

Due to MIAOW's sheer size, there are several limitations imposed upon Neko. The biggest is that instead of the four SIMD and SIMF units available in a standard compute unit, Neko is restricted to one of each. Even in this configuration, Neko accounts for well over 60% of the available logic and attempts to include one more SIMD/F unit resulted in the FPGA router giving up due to the density of the design.

The other major limitation is that currently Neko does not possess a functioning interface to memory. Initial attempts to create one were stymied by an architectural decision made early in MIAOW's development. To read more about it, please refer to the known issues section of the Architecture page.

Before attempting to synthesize Neko, one should have a passing familiarity with the Xilinx toolchain, otherwise one is likely to suffer some significant frustrations.

The version of the Xilinx toolchain used is the ISE 14.7 family. The Vivado series had yet to mature when the project began so the design was made to rely on the known tools. A port to Vivado is feasible, though it will require some rework of the AXI interface used by the compute unit.
### Architecture
Neko is composed of a Microblaze acting as the scheduling unit and memory controller and a MIAOW compute unit connected via the AXI slave burst interface. Control of the compute unit is via a series of command registers that are documented below.