# C++ Programs

We used four C++ programs in our experiments. We only compiled and tested them in Linux, but other OS should work as well. Each program is in a different CMake project. 

The following programs can be compiled for any architecture:
- **ELF Modify**: Finds forgiving zones by randomly inserting bit flips in instructions.
- **ELF to Text**: Prints the code in an ELF file to ARM assembler text so a human can read it.
- **ELF to Binary**: Extract only the executable instructions from an ELF file to compress them. This is done because an ELF file also contains data, and our transformations only influence the code.

The following program **MUST** be compiled for ARM, as it is used to run the transformed ARM programs:
- **ELF Server Runner**: This program receives an address and an input instruction and replaces the current instruction at that particular address with the input instruction. Then, it compares the program's output with the original program's output and reports the differences (if any). By iteratively calling this program and keeping only the modified version, is possible to modify more than one instruction at a time. 

## Compiling the programs
To compile the C++ programs used in our experiments you must (i) install CAPSTONE (ii) 

### Installing dependencies
The only external dependency is the CAPSTONE library. To install CAPSTONE follow [these instructions](http://www.capstone-engine.org/documentation.html). If you are in Ubuntu Linux, you only have to run the following command:

`$ sudo apt-get install libcapstone3 libcapstone-dev`

### Installing the ARM compiling toolchain

You must compile the **ELF Server Runner** to ARM. While you can do this in an ARM CPU computer such as a Raspberry Pi using CMake and Make, we did so using a cross-compile toolchain. The instructions to setup cross compilation [can be found here](https://blog.kitware.com/cross-compiling-for-raspberry-pi/)

### Compiling any of the projects using CMake
To compile each project containing any of the C++ programs we used in our experiments you must:
1. Go to the directory containing the project
2. Run CMake as follows:
`cmake -DCMAKE_BUILD_TYPE=Debug -G "CodeBlocks - Unix Makefiles" /path/containing/project`
3. Then run CMake build as follows: 
`cmake --build /path/containing/project/cmake-build-debug --target all -- -j 4`
