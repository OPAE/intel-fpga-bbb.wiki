# Importing MPF Into a Project #

MPF provides files containing rules for importing its sources and constraints into both ASE for simulation and Quartus for synthesis.

While not required, adopting the convention that the 

## Simulation ##

Include [[BBB_cci_mpf/hw/sim/cci_mpf_sim_addenda.txt|https://github.com/OPAE/intel-fpga-bbb/blob/master/BBB_cci_mpf/hw/sim/cci_mpf_sim_addenda.txt]] using relative includes (-F).

## Synthesis ##

Include [[BBB_cci_mpf/hw/par/qsf_cci_mpf_PAR_files.qsf|https://github.com/OPAE/intel-fpga-bbb/blob/master/BBB_cci_mpf/hw/par/qsf_cci_mpf_PAR_files.qsf]].

## Example ##

The sample CCI-P AFU platform interface, [[cci_afu_with_mpf.sv|https://github.com/OPAE/intel-fpga-bbb/blob/master/samples/tutorial/base/hw/rtl/cci_afu_with_mpf.sv]], instantiates MPF. This module is shared among multiple examples, so MPF options are passed in as preprocessor variables. The variables are set in application-specific code, such as [[samples/tutorial/03_linked_list/hw/rtl/cci_mpf_app_conf.vh|https://github.com/OPAE/intel-fpga-bbb/blob/master/samples/tutorial/03_linked_list/hw/rtl/cci_mpf_app_conf.vh]].

The example imports MPF into simulation in [[base_addenda.txt|https://github.com/OPAE/intel-fpga-bbb/blob/master/samples/tutorial/base/hw/sim/base_addenda.txt]] and into Quartus in [[cci_examples_base_PAR_files.qsf|https://github.com/OPAE/intel-fpga-bbb/blob/master/samples/tutorial/base/hw/par/cci_examples_base_PAR_files.qsf]]. Both import modules depend on the environment variable "FPGA_BBB_CCI_SRC", which must point to the root of the BBB source tree.