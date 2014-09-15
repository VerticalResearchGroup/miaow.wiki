MIAOW was developed using Synopsys VCS. As such the majority of the infrastructure for running tests and analysis is built around VCS. When building or running the tests, it is assumed that the user has sourced the environment script that comes with a VCS install. The build also makes use of PERL for template expansion of certain files. Building of MIAOW has been tested on Linux systems only.

Following are the detailed steps one need to follow to build the MIAOW 

1) Once the MIAOW repo is cloned to your local machine, lets assume $TOP_DIR is the MIAOW folder.
2) Go to the testbench folder of the repo
   cd $TOP_DIR/src/verilog/tb
3) source the environment script that comes with a VCS install.
   Ex: source setup_synopsys (setup_synopsis is the environment script for VCS)
4) make clean - To undo the changes for the build if at all done before
5) make build - Creates verilog files from .vp files in $TOP_DIR/src/verilog/rtl/<module>/. Creates build directory with verilog files under each <module>.



The following commands show how one can build MIAOW and its associated testbench.

    cd src/verilog/tb
    make clean
    make compile

To perform hardware analysis such as area and power, a separate set of scripts is needed. **TO BE UPDATED**