# C++ Programs

We used four C++ programs to perform the computations needed for our experiments:

- **ELFModify**: Finds forgiving zones by randomly inserting bit flips in instructions.
- **ELFToText**: Prints the code in an ELF file to ARM assembler text so a human can read it.
- **ELFToBinary**: Extract only the executable instructions from an ELF file to compress them. This is done because an ELF file also contains data, and our transformations only influence the code.
- **ELF Server Runner**: This program receives an address and an input instruction and replaces the current instruction at that particular address with the input instruction. Then, it compares the program's output with the original program's output and reports the differences (if any). By iteratively calling this program and keeping only the modified version, is possible to modify more than one instruction at a time. 

Each program is in a different CMake project and on this page, we give instructions on how to compile each one. We only compiled and tested them in Linux, but other OS should work as well. 

**Note:** *Do not confuse these programs with the ones in our dataset. Dataset programs were used as data, these were used to perform computations for our experiments.*

## Compiling **ELFModify**

ELFModify depends on the CAPSTONE library. To install CAPSTONE follow [these instructions](http://www.capstone-engine.org/documentation.html). If you are in Ubuntu Linux, you only have to run the following command:
`$ sudo apt-get install libcapstone3 libcapstone-dev`

Once CAPSTONE is installed:
1. Go to the directory containing the **ELF Modify** project.
2. Run CMake as follows:
`cmake -DCMAKE_BUILD_TYPE=Debug -G "CodeBlocks - Unix Makefiles" /path/containing/project`
3. Then run CMake build as follows: 
`cmake --build /path/containing/project/cmake-build-debug --target all -- -j 4`

## Compiling **ELFToText**

ELFToText depends on the CAPSTONE library. To install CAPSTONE follow [these instructions](http://www.capstone-engine.org/documentation.html). If you are in Ubuntu Linux, you only have to run the following command:
`$ sudo apt-get install libcapstone3 libcapstone-dev`

Once CAPSTONE is installed:
1. Go to the directory containing the **ELFToText** project.
2. Run CMake as follows:
`cmake -DCMAKE_BUILD_TYPE=Debug -G "CodeBlocks - Unix Makefiles" /path/containing/project`
3. Then run CMake build as follows: 
`cmake --build /path/containing/project/cmake-build-debug --target all -- -j 4`

## Compiling **ELFToBin**

ELFToBin depends on the CAPSTONE library. To install CAPSTONE follow [these instructions](http://www.capstone-engine.org/documentation.html). If you are in Ubuntu Linux, you only have to run the following command:
`$ sudo apt-get install libcapstone3 libcapstone-dev`

Once CAPSTONE is installed:
1. Go to the directory containing the **ELFToBin** project.
2. Run CMake as follows:
`cmake -DCMAKE_BUILD_TYPE=Debug -G "CodeBlocks - Unix Makefiles" /path/containing/project`
3. Then run CMake build as follows: 
`cmake --build /path/containing/project/cmake-build-debug --target all -- -j 4`


## Compiling **ELF Server Runner**

You must compile the **ELF Server Runner** to ARM. While you can do this in an ARM CPU computer such as a Raspberry Pi using CMake and Make, we did so using a cross-compile toolchain. The instructions to setup cross compilation [can be found here](https://blog.kitware.com/cross-compiling-for-raspberry-pi/)

### Dependencies

#### CAPSTONE

ELFToBin depends on the CAPSTONE library. There is also a CAPSTONE distribution for Raspbian, so the process is very similar to Ubuntu. To install CAPSTONE follow [these instructions](http://www.capstone-engine.org/documentation.html). If you are in Raspbian Linux, you only have to run the following command:

`$ sudo apt-get install libcapstone3 libcapstone-dev`

#### ZeroMQ
ELFToBin depends on the ZeroMQ library. To install ZeroMQ follow [these instructions](http://zeromq.org/area:download). In Ubuntu or Raspbian, you might run the following commands:

`sudo echo "deb http://download.opensuse.org/repositories/network:/messaging:/zeromq:/release-stable/Debian_9.0/ ./" >> /etc/apt/sources.list`

`sudo wget https://download.opensuse.org/repositories/network:/messaging:/zeromq:/release-stable/Debian_9.0/Release.key -O- | sudo apt-key add`

`sudo apt-get install libzmq3-dev`

### Build

Once CAPSTONE is installed:
1. Go to the directory containing the **ELF Server Runner** project.
2. Run CMake as follows:
`cmake -DCMAKE_BUILD_TYPE=Debug -G "CodeBlocks - Unix Makefiles" /path/containing/project`
3. Then run CMake build as follows: 
`cmake --build /path/containing/project/cmake-build-debug --target all -- -j 4`

