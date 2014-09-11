**TODO: ADD BOOTSTRAPPING DOCUMENTATION**
## Background
As part of demonstrating the basic soundness and correctness of MIAOW's design, it was implemented onto a Virtex7 FPGA using the VC707 evaluation board. This variation is dubbed Neko and the following is a guide to bootstrapping and using it.

Due to MIAOW's sheer size, there are several limitations imposed upon Neko. The biggest is that instead of the four SIMD and SIMF units available in a standard compute unit, Neko is restricted to one of each. Even in this configuration, Neko accounts for well over 60% of the available logic and attempts to include one more SIMD/F unit resulted in the FPGA router giving up due to the density of the design.

The other major limitation is that currently Neko does not possess a functioning interface to memory. Initial attempts to create one were stymied by an architectural decision made early in MIAOW's development. To read more about it, please refer to the current limitations section of the [Architecture Overview](https://github.com/VerticalResearchGroup/miaow/wiki/Architecture-Overview) page.

Before attempting to synthesize Neko, one should have a passing familiarity with the Xilinx toolchain, otherwise one is likely to suffer some significant frustrations.

The version of the Xilinx toolchain used is the ISE 14.7 family. The Vivado series had yet to mature sufficiently when the project began so the decision was made to rely on the known tools. A port to Vivado is feasible, though it will require some rework of the AXI interface used by the compute unit. Note that despite everything else with MIAOW having been done on Linux, due to the Xilinx toolchain's brittleness FPGA bringup was done on Windows 7. Windows 7 was specifically used because of additional breakages in the ISE toolchain in Windows 8 and later, breakages that are unlikely to be fixed now that Xilinx has shifted its focus to the Vivado toolchain.

One final caveat is the reminder that the FPGA project is effectively an export of the repository source. If you make changes or fixes, make sure that they are also applied to the original repository source, otherwise they will get lost the next time you do a new export.
## Architecture
Neko is composed of a Microblaze acting as the scheduling unit and memory controller and a MIAOW compute unit connected via the AXI slave burst interface. Control of the compute unit is via a series of command registers that are documented below.
## Command Registers
The registers as exposed by the AXI slave burst interface are memory mapped based on how the FPGA is configured by the user. The following represent offsets from the start of whatever address range was reserved for the compute unit.
### Address Space Regions
The address space is broken up into distinct blocks to make it fairly intuitive what a register is for.

Region | Base Address | Purpose
----|------|----
Control Interface | 0x00000000 | Control registers
Program Interface | 0x00001000 | Program loading interface
GPR Interface | 0x00002000 | Register file reading and writing interface
PC Interface | 0x00003000 | Performance counter interface
Misc Interface | 0x00004000 | Placeholder, used for testing as needed
### Control Interface
The control interface is used to fill in the configuration values needed by the compute unit to actually execute a program. It is also how one starts execution of a kernel and determines when execution has been completed. The offsets are based on the region offsets specified above.

Register | Address Offset | Purpose
----|------|----
waveID | 0x00000000 | Wave ID
baseVGPR | 0x00000004 | Starting address inside vector register file
baseSGPR | 0x00000008 | Starting address inside scalar register file
baseLDS | 0x0000000C | Starting address for memory operations
waveCount | 0x00000010 | TODO: DOCUMENT
pcStart | 0x00000014 | Starting value of program counter
execute | 0x00000018 | Begin kernel execution
resultsReady | 0x0000001C | Status indicating kernel completion

### Program Interface
To load a program, first set the address and then write the instruction. Writing a value to the instruction value register will automatically see it written to the address previously specified.

Register | Address Offset | Purpose
----|------|----
Instruction Value | 0x00000000 | Instruction to load
Address Value | 0x00000004 | Address to load instruction to

### GPR Interface
For testing purposes, the GPR interface provides the ability to fill in both the scalar and vector register files. For the scalar register file you have the ability to preload four 32bit words at a time to write out to a specific address. Via the same set of control registers you can also read out four 32bit words. Note that the addresses used must be aligned. Below is not just the control register offsets but also the commands one can perform on the register files.

Register | Address Offset | Purpose
----|------|----
command | 0x00000000 | Command to execute
quadBaseAddr | 0x00000004 | Starting address to issue quad command
dataReg0 | 0x00000008 | First data register
dataReg1 | 0x0000000C | Second data register
dataReg2 | 0x00000010 | Third data register
dataReg3 | 0x00000014 | Fourth data register

### SGPR Commands

Command | Value | Purpose
----|------|----
Quad Write | 0x00000001 | Write four words to register file
Dual Write | 0x00000002 | Write two words to register file

### PC Interface
MIAOW has a series of hooks built into the compute unit for generating kernel execution traces. These hooks are exposed as performance counters in the Neko implementation. The performance counters have limited storage and for that reason the granularity at which they capture values can be controlled. The performance counters also only run when a kernel is being executed.

**TODO: DOUBLECHECK PC COUNTER ADDRESSES**

## Sources
Because of the way Xilinx's toolchain works a distinct build process was added to the project's Makefile to create a copy of the Verilog files ready to use with them. Some of the differences include injecting additional includes and defines into the top of the copies made.  The command itself is more or less self-explanatory.

    make fpga

This will create a directory called fpga_core whose contents will ultimately go into the verilog folder of the ISE project.

## EDK
The following is a guide to creating a Xilinx EDK project suitable for embedding MIAOW's compute unit into. Note that a few steps require manually editing files or copying content from the template files provided in the scripts/xilinx folder. Screenshots have been attached to help walk through the process.

* Create a new EDK project. Note for our purposes we are assuming this project is being built for the VC707 evaluation board. This is the only Xilinx board we support, primarily because none of the other ones have anywhere near enough logic to fit even the truncated compute unit that Neko represents. Make sure that you choose to create an AXI system as PLB is effectively deprecated.

[[files/EDKStep1.png]]
[[files/EDKStep2.png]]

* Note that we run the system at 50MHz. This is both because attempts to synthesize MIAOW at 100 MHz results in timing violations and also because it makes life easier double clocking the block RAMs used for the register files.

[[files/EDKStep3.png]]

* Once the EDK project is done you need to create an IP core. We recommend naming the IP core miaow just to save you the hassle of having to change a directory name in one of the helper templates in the scripts/xilinx folder.

[[files/IPCoreStep1.png]]
[[files/IPCoreStep2.png]]

* The IP core currently uses the AXI burst interface for communicating with the Microblaze. Presently we keep the interface in slave mode.

[[files/IPCoreStep3.png]]

* We specify five address ranges primarily for convenience purposes. As noted above, four are actively used and the last one was often used for diagnosis purposes during development.

[[files/IPCoreStep4.png]]

* Note that we request that the peripheral creator generate the user_logic stub in Verilog instead of VHDL. This file will be getting replaced anyway however. Using Verilog in general has a couple of consequences that we will touch upon later, or that you may have run into already if you have any experience with Xilinx's toolchain. We also want an ISE project generated for convenience purposes.

[[files/IPCoreStep5.png]]

## ISE
### Configuration
In the generated ISE project, you will need to add all of the MIAOW source files that were dumped in fpga_core into the project's verilog directory. In addition to this, you must make a couple of manual modifications to various project files, principally the pao file and the mpd file in the project's data directory.

The pao file basically provides a list of all the source files that EDK needs to find in order to synthesize the IP core. For Verilog projects ISE does not automatically add them so you need to do it by hand, or, just copy and paste in the pao file in the pao file in the scripts/xilinx directory of the repository, assuming you followed our advice about using the same naming convention when creating the IP core.

The mpd file needs modification because the compute unit actually takes in two separate clock signals, the first being the system clock running at 50MHz and the second being the double clock running at 100MHz. Again you could probably copy in the mpd file from the scripts/xilinx directory, but the only line that really matters is the following.

    PORT CLK_DOUBLE = "", DIR = I, SIGIS = CLK

Add that to the bottom before the END line and things should be good to go. Just remember to hook up that pin to the 100MHz clock in EDK.

### Block RAM
Neko uses the block RAMs for the register files and you will need to instantiate them in the ISE project. You do this by going to Project and adding a new source, selecting the IP type and choosing the block RAM option. We recommend that the IP be named just 'block_ram' for convenience purposes, as that is what we used when actually instantiating them in the source code, a minimum height of 256, true 32bit addressing, and true dual port.

Another gotcha, again due to the uneven support for Verilog that the toolchain suffers from, is that after synthesis in EDK you need to manually copy in the block_ram.ngc file into the implementation folder before you can generate a bitstream.

## Xilinx Datasheets Used
* PG162 AXI Master Burst
* UG470 7 Series Config
* UG472 7 Series Clocking
* UG743 7 Series Memory Resources
* UG761 AXI Reference Guide