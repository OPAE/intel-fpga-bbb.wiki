# MPF Software #

MPF software falls into three main categories:
1. Interdependent hardware and software, such as [[VTP|MPF-VTP-Virtual-to-Physical]]. [[VTP|MPF-VTP-Virtual-to-Physical]] constructs a page table in software and the hardware walks the page table to translate from virtual to physical addresses.
2. Software that dynamically configures hardware, such as [[VC Map|MPF-VC-Map]], which can pick from a variety of channel mapping strategies at run time.
3. Software that returns hardware counters and statistics.

## Interface ##

MPF software is written in C and is layered on top of [[OPAE|https://opae.github.io/]]. Once an FPGA connection is open, initialize MPF with [[mpfConnect()|https://opae.github.io/mpf/connect_8h.html]].

The [[base tutorial modules|https://github.com/OPAE/intel-fpga-bbb/tree/master/samples/tutorial/base/sw]] invoke some MPF services, including memory allocation with VTP.

The [[MPF C API|https://opae.github.io/mpf/]] is annotated with Doxygen. Documentation for the master branch is maintained on [[opae.github.io|https://opae.github.io/mpf/]]. It can also be compiled in a checked out copy of the repository by invoking

    $ make doc

in the [[top-level cmake build directory|Installation]].