# C++ Programs

We used four C++ programs in our experiments. We only compiled and tested them in Linux, but other OS should work as well.

The following programs can be compiled for any architecture:
- **ELF Modify**: Finds forgiving zones by randomly inserting bit flips in instructions.
- **ELF to Text**: Prints the code in an ELF file to ARM assembler text so a human can read it.
- **ELF to Binary**: Extract only the executable instructions from an ELF file to compress them. This is done because an ELF file also contains data, and our transformations only influence the code.

The following program **MUST** be compiled for ARM, as it is used to run the transformed ARM programs:
- **ELF Server Runner**: This program receives an address and an input instruction and replaces the current instruction at that particular address with the input instruction. Then, it compares the program's output with the original program's output and reports the differences (if any). By iteratively calling this program and keeping only the modified version, is possible to modify more than one instruction at a time. 

## Compiling the programs

### Installing dependencies
The only external dependency is the CAPSTONE library. To install CAPSTONE follow [these instructions](http://www.capstone-engine.org/documentation.html). If you are in Ubuntu Linux, you only have to run the following command:

`$ sudo apt-get install libcapstone3 libcapstone-dev`

### Installing the ARM compiling toolchain

In order to compile the **ELF Server Runner** you must use a ARM compiler. You can either compile this program in an ARM CPU computer such as a Raspberry Pi, or you can use a cross-compile toolchain. Ours can be found in this repository **HERE!!!!!!**. If you want to cross-compile, you will have to configure CMake to use this tool chain using this CMake toolchain file **HERE!!!!!!!!**. The instructions on how to do this can be found here
