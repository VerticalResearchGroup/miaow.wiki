# Frequently asked questions

### Why are you releasing this?

For others to use in whatever way they please and contribute back to the project and improve the tool. One immediate use of MIAOW is in academic research which critically lacks any low-level GPU implementation. Our long term vision is to move forward the movement of Open Source Hardware by contributing an open source GPU implementation to it.

### Has this technical documentation been scientifically peer-reviewed?

NO. It has NOT. It is currently under review. 

### What evidence do you have that MIAOW has any resemblance to “actual” GPUs?

We have NO CONCRETE evidence. Actual GPU designs are proprietary and the only information we have is what information has been made publicly available. By looking at our architecture whitepaper, the RTL, and the description of tradeoffs you will come to realize MIAOW is one reasonable way to build a GPU. Especially if you look at the whitepaper, you will see an analysis that shows MIAOW is a reasonable implementation.

### Do you have any affiliation with GPU manufacturers?

NO.

### Do real GPU designers consider this design reasonable?

We cannot share any concrete information. We have obtained anecdotal and informal comments to the effect: nothing here looks unreasonable or vastly different from commercial designs.


### Who should NOT use MIAOW?

Do not use MIAOW if any of the following conditions are true in your case.

1. Do not know Verilog.
2. Do not know logic design.
3. Do not know what a GPU is.
4. After reading the architecture whitepaper and you are still unable to understand for yourself: “the description of the implementation choices, and the relative strengths and weaknesses of MIAOW relative to real GPU implementations. “

### What MIAOW is NOT meant for.

1. Generating area, power estimates for GPUs for your .* SIGARCH conference/journal paper.

### What MIAOW is meant for.

1. Understanding design complexity or timing impact of a microarchitecture design technique.
2. Exploring research ideas that require RTL or gate level representation of a GPU - reliability studies for example.
3. If you want to build your own GPU and need the core compute unit.
4. Generating long running address traces or BIG workloads that are infeasible on simulators.
5. Other uses you may think of.

DISCLAIMER 1: Any quantitative result of ANY BEHAVIOR modeled on MIAOW does NOT mean similar quantitative results will be seen on a commercial GPU.

DISCLAIMER 2: One should NOT presume MIAOW to be identical with ANY commercial GPU microarchitecture.

### What are some things to be cautious about when using MIAOW?

If possible use a register file compiler/wrapper that you have available and replace our flip-flop based design. Because of licensing issues we cannot distribute anything better. Synopsys for example provides a register file/SRAM compiler for academic use.

### What are known problems in MIAOW?

1. Memory system design is known to be a problematic design. More details coming soon.

### What can Neko - the FPGA version of MIAOW do?

Neko is able to run unit tests not related to memory operations. As work on Neko was what precipitated a redesign of the memory interface, until that rework is complete Neko cannot run memory related instructions and the more complex benchmarks that rely upon them.

### Is MIAOW a complete GPU?

NO. MIAOW attempts to do just the programmable part of what modern GPUs do - in a sense it is purely a GPGPU.

### What are the license terms for this?

MIAOW RTL and benchmarks are released under a relatively permissive license 3-clause BSD license. See our LICENSE file for details. The multi2sim verification/reference simulator with our patches is released under a GPL license.

