**TODO: ADD BOOTSTRAPPING DOCUMENTATION**
## Background
As part of demonstrating the basic soundness and correctness of MIAOW's design, it was implemented onto a Virtex7 FPGA using the VC707 evaluation board. This variation is dubbed Neko and the following is a guide to bootstrapping and using it.

Due to MIAOW's sheer size, there are several limitations imposed upon Neko. The biggest is that instead of the four SIMD and SIMF units available in a standard compute unit, Neko is restricted to one of each. Even in this configuration, Neko accounts for well over 60% of the available logic and attempts to include one more SIMD/F unit resulted in the FPGA router giving up due to the density of the design.

The other major limitation is that currently Neko does not possess a functioning interface to memory. Initial attempts to create one were stymied by an architectural decision made early in MIAOW's development. To read more about it, please refer to the current limitations section of the [Architecture Overview](https://github.com/VerticalResearchGroup/miaow/wiki/Architecture-Overview) page.

Before attempting to synthesize Neko, one should have a passing familiarity with the Xilinx toolchain, otherwise one is likely to suffer some significant frustrations.

The current iteration of Neko requires Vivado 2015.1 at a minimum. It is also recommended that users remain on Windows 7 or 8/8.1 at this time.

One final caveat is the reminder that the FPGA project is effectively an export of the repository source. If you make changes or fixes, make sure that they are also applied to the original repository source, otherwise they will get lost the next time you do a new export.
## Architecture
Neko is composed of a Microblaze acting as the scheduling unit and memory controller and a MIAOW compute unit connected via an AXI-lite interface. Control of the compute unit is via a series of command registers that are documented below.
## Command Registers
The registers as exposed by the AXI-lite interface are memory mapped based on how the FPGA is configured by the user. The following represent offsets from the start of whatever address range was reserved for the compute unit. At present the register addresses are somewhat haphazardly assigned. In the future a more coherent schema will likely be put together.

### Control Interface
The control interface is used to fill in the configuration values needed by the compute unit to actually execute a program. It is also how one starts execution of a kernel and determines when execution has been completed. The offsets are based on the region offsets specified above.

Register | Address Offset | Purpose
----|------|----
Execute | 0x00000000 | Write to to begin kernel execution, read from to check for kernel completion
Wave ID | 0x00000004 | Wave ID
Base VGPR | 0x00000008 | Starting address inside vector register file
Base SGPR | 0x0000000C | Starting address inside scalar register file
Base LDS | 0x00000010 | Starting address for memory operations
Wave Count | 0x00000014 | TODO: DOCUMENT
PC Start | 0x00000018 | Starting value of program counter

### Program Interface
To load a program, first set the address and then write the instruction. Writing a value to the instruction value register will automatically see it written to the address previously specified.

Register | Address Offset | Purpose
----|------|----
Instruction Address | 0x0000001C | Address to load instruction to
Instruction Value | 0x0000001C | Instruction to load

### GPR Interface
For testing purposes, the GPR interface provides the ability to fill in the scalar register file. The interface provides the ability to preload four 32bit words at a time to write out to a specific base address. Via the same set of control registers you can also read out four 32bit words. Note that the addresses used must be aligned. To read content from the register file, simply read from the data register addresses.

Register | Address Offset | Purpose
----|------|----
command | 0x00000028 | Writing to this address will trigger a write to the SGPR with the current address and data values
quadBaseAddr | 0x0000002C | SGPR base address to use for next operation
dataReg0 | 0x00000030 | First data register
dataReg1 | 0x00000034 | Second data register
dataReg2 | 0x00000038 | Third data register
dataReg3 | 0x0000003C | Fourth data register

### PC Interface
MIAOW has a series of hooks built into the compute unit for generating kernel execution traces. These hooks are exposed as performance counters in the Neko implementation. The performance counters have limited storage and for that reason the granularity at which they capture values can be controlled. The performance counters also only run when a kernel is being executed.

NOTE: The above is half lies, the intent is to implement granularity support but right now it only works on a per cycle basis for recording.

NOTE: This interface is still undergoing development and will grow over time.

Register | Address Offset | Purpose
----|------|----
Cycle Counter | 0x000000C0 | Cycles the current kernel has used to execute
PC Value | 0x000000C4 | Current PC value

## Sources
Because of the way Xilinx's toolchain works a distinct build process was added to the project's Makefile to create a copy of the Verilog files ready to use with them. Some of the differences include injecting additional includes and defines into the top of the copies made.  The command itself is more or less self-explanatory.

    make fpga

This will create a directory called fpga_core whose contents will ultimately go into the source folder of the Vivado project directory.

** WARNING: This section of the documentation is seeing heavy churn right now as we finalize a proper Vivado project. Our hope is to create a version that can be checked out and directly opened, but Vivado's unfriendliness with revision control may ultimately require manual bootstrapping of a project.

## Vivado
The following is a guide to creating a Vivado project suitable for embedding MIAOW's compute unit into. Note that a few steps require manually editing files or copying content from the template files provided in the scripts/xilinx folder. Screenshots have been attached to help walk through the process.

* Create a new Vivado project. Note for our purposes we are assuming this project is being built for the VC707 evaluation board. This is the only Xilinx board we support, primarily because it is the only development board we have access to that is large enough to support Neko. If one wishes to donate a VC709 or VCU108 board, please do get in touch with us at miaowgpu@cs.wisc.edu and we can talk.

The following images indicate the relevant options to select in the Vivado project creator.
NOTE: Images need to be replaced.
[[files/vivado_step_1.png]]
[[files/vivado_step_2.png]]
[[files/vivado_step_3.png]]

* Note that we run the system at 50MHz. This is both because attempts to synthesize MIAOW at 100 MHz results in timing violations.
[[files/vivado_step_4.png]]

* At the same time, in the Board tab, change the Board Interface for CLK_IN1 to Custom instead of sys diff clock.
[[files/vivado_step_5.png]]

* The MicroBlaze template project as created by Vivado does not include a MIG for controlling the DDR3 memory on the VC707 board. This needs to be added manually. Do so with the IP adder but do not run block or connection automation just yet. Based off of the documentation in chapter 4 of Xilinx's UG898 the MIG needs to be what the external clock is connected to. Disconnect the input clock signal from the clock generator and connect it instead to the MIG as shown in the screenshot below. Then run block automation.

[[files/vivado_step_6.png]]

* Note that out of sheer stubbornness Vivado might attempt to add another input clock and connect it to the MIG. If it does so, remove the new input clock and stick with the old sys_diff_clock signal and reconnect it to the MIG.

* Now that the MIG configuration is complete you should see a ui_clk port on its block. Connect that to the clk_in1 port of the clocking wizard like so. After this run the connection automation. Once done, you will have the base MicroBlaze project that MIAOW will plug into.

[[files/vivado_step_7.png]]
[[files/vivado_step_8.png]]

The MIAOW compute unit is incorporated into the Vivado block design as a separate IP. For our purposes it is recommended that one view the following [tutorial](http://www.xilinx.com/training/vivado/creating-an-axi-peripheral-in-vivado.htm) from Xilinx to get a basic idea of how to create AXI peripherals.

**ALL STEPS BELOW THIS LINE ARE OUT OF DATE AND SHOULD NOT BE FOLLOWED**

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