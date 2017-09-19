# Installing and Using Basic Building Blocks #

## Software ##

Some building blocks, such as MPF, include software that dynamically configures and interacts with the BBB hardware. The process for building and installing BBB software include files and libraries is nearly identical to the recipe for [[building and installing the OPAE SDK|https://opae.github.io/docs/install_guide/installation_guide.html#opae-sdk-build-installation-with-opae-sdk-source-package]].

Start by cloning the BBB repository:

    $ git clone https://github.com/OPAE/intel-fpga-bbb

Build the BBB libraries:

    $ cd intel-fpga-bbb
    $ mkdir mybuild
    $ cd mybuild
    $ cmake ..
    $ make
    $ make install

By default, the BBBs will be installed into /usr/local and integrated into the OPAE SDK trees. You can change this installation prefix from /usr/local into something else by adding -DCMAKE_INSTALL_PREFIX=<new prefix> to the cmake command above. In most cases, you should choose the same CMAKE_INSTALL_PREFIX for both the OPAE SDK and the BBBs.

## Hardware ##

Start by defining the environment variable FPGA_BBB_CCI_SRC with the full path of the intel-fpga-bbb directory created in the _git clone_ step above. By convention, synthesis scripts import building blocks through this variable.

The hardware (_hw_) tree of each building block contains three directories: _rtl_, _sim_ and _par_. Source code is in the _rtl_ directory. The _sim_ and _par_ directories contain rules for important source and timing constraints into ASE (_sim_) and Quartus (_par_).

### Simulation ###

Use a relative include (-F) to import a building block's sources for simulation in ASE. For example:

    # Include MPF
    -F $FPGA_BBB_CCI_SRC/BBB_cci_mpf/hw/sim/cci_mpf_sim_addenda.txt

    # Include clock crossing FIFO
    -F $FPGA_BBB_CCI_SRC/BBB_ccip_async/hw/sim/ccip_async_sim_addenda.txt

The [[02_hello_world_mpf|https://github.com/OPAE/intel-fpga-bbb/tree/master/samples/tutorial/02_hello_world_mpf]] tutorial, included in the BBB repository, uses this mechanism. It includes a script for configuring ASE and a hierarchy of simulator include files to specify SystemVerilog sources. The overall structure is described in the tutorial [[README|https://github.com/OPAE/intel-fpga-bbb/blob/master/samples/tutorial/README]] file.

### Quartus Synthesis ###

Each building block provides a _qsf_ file in _hw/par_ that imports both sources and timing constraints into Quartus. Include these _qsf_ files during synthesis, placement and routing phases. The mechanism is similar to the recommendation for simulation:

    ## Import MPF and async FIFO libraries
    source $::env(FPGA_BBB_CCI_SRC)/BBB_cci_mpf/hw/par/qsf_cci_mpf_PAR_files.qsf
    source $::env(FPGA_BBB_CCI_SRC)/BBB_ccip_async/hw/par/ccip_async_addenda.qsf

The [[03_linked_list|https://github.com/OPAE/intel-fpga-bbb/tree/master/samples/tutorial/03_linked_list]] tutorial describes one method of defining a build environment that imports BBBs.