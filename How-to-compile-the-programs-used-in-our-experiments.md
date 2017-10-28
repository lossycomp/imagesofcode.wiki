# C++ Programs

We used four C++ programs in our experiments:

The following programs can be compiled for any architecture:
- **ELF Modify**: Finds forgiving zones by randomly inserting bit flips in instructions.
- **ELF to Text**: Prints the code in an ELF file to ARM assembler text so a human can read it.
- **ELF to Text**: Extract only the executable instructions from an ELF file to compress them. This is done because an ELF file also contains data, and our transformations only influence the code.

The following program **MUST** be compiled for ARM
- **ELF Server Runner**: This program receives an address and an input instruction and replaces the current instruction at that particular address with the input instruction. Then, it compares the program's output with the original program's output and reports the differences (if any). By iteratively calling this program and keeping only the modified version, is possible to modify more than one instruction at a time. 



## Compiling these programs

### Installing dependencies
These programs depend on the CAPSTONE library. To install CAPSTONE follow [these instructions](http://www.capstone-engine.org/documentation.html).
