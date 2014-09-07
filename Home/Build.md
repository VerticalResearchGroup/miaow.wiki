MIAOW was developed using Synopsys VCS. As such the majority of the infrastructure for running tests and analysis is built around VCS. When building or running the tests, it is assumed that the user has sourced the environment script that comes with a VCS install. The build also makes use of PERL for template expansion of certain files. Building of MIAOW has been tested on Linux systems only.

The following commands show how one can build MIAOW and its associated testbench.

    cd src/verilog/tb
    make clean
    make compile

To perform hardware analysis such as area and power, a separate set of scripts is needed. **TO BE UPDATED**