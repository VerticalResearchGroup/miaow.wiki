# Frequently asked questions

### Why are you releasing this?

For others to use in whatever way they please and contribute back to the github and improve the tool. One immediate use of MIAOW is in academic research which critically lacks any low-level GPU implementation. Our long term vision is to move forward the movement of Open source hardware by contributing an open source GPU implementation to it.

### Has this technical documentation been scientifically peer-reviewed?

NO. It has NOT. It is currently under review. 

### What evidence do you have that MIAOW has any resemblance to “actual” GPUs?

We have NO CONCRETE evidence. Actual GPU designs are proprietary and the only information we have is what information has been made publicly available. By looking at our design documentation, the RTL, and the description of tradeoffs you will come to realize MIAOW is one reasonable way to build a GPU. Especially if you look at section 2.5 of the technical documentation and Table 5, you will see an analysis that shows MIAOW is a reasonable implementation.

### Do you have any affiliation with GPU manufacturers?

NO.

### Do real GPU designers consider this design reasonable?

We cannot share any concrete information. We have obtained anecdotal and informal comments to the effect: nothing here looks unreasonable or vastly different from commercial designs.


### Who should NOT use MIAOW?

Do not use MIAOW if any of the following conditions are true in your case.

1. Do not know Verilog
2. Do not know logic design
3. Do not know what a GPU is
4. After reading Section 2.5 and Table 5 in the accompanying technical report you are still unable to understand for yourself: “the description of the implementation choices, and the relative strengths and weaknesses of MIAOW relative to real GPU implementations. “

### What MIAOW is NOT meant for.

1. Generating area, power estimates for GPUs for your .* SIGARCH conference/journal paper.

### What MIAOW is meant for.

1. Understanding design complexity or timing impact of a microarchitecture design technique.
2. Exploring research ideas that require RTL or gate level representation of a GPU - reliability studies for example.
3. If you want to build your own GPU.
4. Generating long running address traces or BIG workloads that are infeasible on simulators.
5. Other uses you may think of.

DISCLAIMER 1: Any quantitative result of ANY BEHAVIOR modeled on MIAOW does NOT mean similar quantitative results will be seen on a commercial GPU.

DISCLAIMER 2: MIAOW is NOT identical to or attempt to resemble ANY commercial GPU microarchitecture.

### What are some things to be cautious about when using MIAOW?

If possible use a register file compiler/wrapper that you have available and replace our flip-flop based design. Because of licensing issues we cannot distribute anything better. Synopsys for example provides a register file/SRAM compiler for academic use.

### What are known problems in MIAOW?

1. Memory system design is known to be a poor design. More details coming soon.

### What can the Neko - the FPGA version of MIAOW do?

Neko is able to run unit tests not related to memory operations. As work on Neko was what precipitated a redesign of the memory interface, until that rework is complete Neko cannot run memory related instructions and the more complex benchmarks that rely upon them.

### Is MIAOW a complete GPU?

NO. MIAOW attempts to do just the programmable part of what modern GPUs do - in a sense it is purely a GPGPU.