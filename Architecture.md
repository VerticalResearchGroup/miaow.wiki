# Overview
MIAOW implements a subset of the Southern Island (SI) ISA released by AMD. Included with the project are instruction traces and memory values for benchmarks provided by the AMD APP SDK, all of which are supported on MIAOW. What follows is an overview of MIAOW's design, based largely on AMD's public documentation of its Graphics Core Next (GCN) micro-architecture, as well as a discussion of some of the micro-architectural decisions made during the design and implementation.

## Terminology
Some terminology that is used throughout the documentation that we feel is only courteous to introduce here to avoid confusion.
* Compute Unit (CU): The module that actually performs the computation.
* Dispatcher: The module that schedules workloads on CUs. The Vertical Research Group has produced several variants from pure software to pure hardware over the course of development. The dispatcher is intended to receive workloads from the main processor, much as commercial GPUs receive kernels and shaders in PCs.
* Wavefront: Known as a 'warp' in NVidia documentation. It is basically the collection of threads (64) that have been scheduled to run on a compute unit. This is the unit of execution that the dispatcher schedules on CUs.

# MIAOW
A complete MIAOW instantiation is intended to be composed of all the components needed to make up a fully functional GPU. These include not only the CUs and the dispatchers that control them but also the memory controller that mediates between the CUs and device memory. There also exists dedicated L1 caches for scalar data and instructions and a unified L2 cache.

## Compute Unit
The CU is composed of the modules needed to perform both scalar and vector arithmetic operations. A fetch unit acts as the interface between the CU and the dispatcher, receiving the information needed to execute a wavefront when one is scheduled to the CU. A wavepool acts as a queue for all instructions that have been fetched. It is capable of keeping track of and supporting up to 40 different wavefronts at a time. The decode unit handles instruction decoding and also collating 64bit instructions. It also determines which ALU will carry out the instruction and perform address translation for the registers. The issue unit tracks all in-flight instructions and the resources they are using, resolving dependencies between them. It ensure that all the resources an instruction needs are available before allowing it to execute.

The CU supports both vector and scalar operations. In a full instantiation of the CU the vector ALUs are organized into banks of sixteen with four banks each for integer and and floating point inputs. This provides 64 ALUs to support simultaneous execution of all 64 threads in a wavefront assuming no conflicts of other resources.

Memory resources in the CU are organized into registers, a local scratch pad, and an interface to device memory. Registers are separated into dedicated register files for scalar and vector operations with the ports of the vector register file appropriately widened to support simultaneous access from an entire bank of vector ALUs.

## Dispatcher
Several dispatchers have been developed for testing MIAOW. The original one was a combination of Verilog and C code that acted as the testbench for running the unit tests and larger benchmarks. Another software dispatcher was implemented as an embedded C program for the Microblaze processor on the Virtex7 FPGA.

A hardware dispatcher was also implemented for MIAOW. It keeps track of allocated resources as well as workgroups that the CPU has requested it run. When a CU with sufficient resources becomes available, it will then divide the workgroup into wavefronts and hand each wavefront to the CU.

# Micro-architecture Design Decisions
One question asked by many people is whether MIAOW is a realistic implementation of a GPU. Anecdotal statements by industry engineers that we have spoken with indicate that they do not see anything severely out of place. Some of the most contentious feedback from non-industry sources has fixated on the instruction fetch width and issue rate, primarily because MIAOW's fetch bandwidth is narrower than that specified by GCN.

## Fetch Bandwidth
MIAOW's fetch unit currently fetches a single instruction at a time whereas the GCN documentation specifies a 16 or 32 instruction fetch. This we speculate to be due to a cache line alignment. The bandwidth of the fetch unit is highly dependent on the memory used to store instructions and is therefore highly subject to change. For this reason we focused on making the fetch unit easily modifiable instead of trying to settle on a hard bandwidth size.

## Issue Rate


# Current Limitations and Future Improvements
MIAOW currently has two major limitations in its implementation, both of which would need to be resolved to put MIAOW into production as an actual graphics card. The first one also has an impact on its usage for GPGPU purposes. Specifically, MIAOW's memory interface is still in a state of flux. During work to bring up MIAOW on an FPGA it was noted that the existing memory interface was too wide and deep and that attempting to abstract over it would have resulted in significant overhead. The decision was made to rework the compute unit's pipeline, namely in the issue unit, to allow for a more practical memory interface. This work has not yet been completed.

The second limitation is with respect to MIAOW's usage as a graphics unit. As MIAOW was implemented for experimenting with GPGPU workloads, it is missing some instructions and functionality that were purely for graphics such as texture support and the like. It also does not have anything to actually output graphics. The set of supported instructions would need to be expanded and the auxiliary logic for graphic output would also need to be implemented, though the latter is more of an electrical design issue than the more digital logic one of the extra instructions.

# Additional Documentation