We used four C++ programs in our experiments:

- **ELF Modify**: Finds forgiving zones by randomly inserting bit flips in instructions.
- **ELF to Text**: Prints the code in an ELF file to ARM assembler text so a human can read it.
- **ELF to Text**: Extract only the executable instructions from an ELF file to compress them. This is done because an ELF file also contains data, and our transformations only influence the code.
- **ELF Server Runner**: This is a program that receives an address and an input instruction and replaces the current instruction at that particular address with the input instruction. Then, it compares the program's output with the original program's output and reports the differences (if any). 