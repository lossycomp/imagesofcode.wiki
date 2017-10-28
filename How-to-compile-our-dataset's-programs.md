Our dataset is composed by seven programs from the [MiBench suite](http://vhosts.eecs.umich.edu/mibench/), a collection of representative embedded applications and libraries.

You must compile all the programs in our dataset to ARMv5 32-bits. This is because all of our scripts expect this ISA. To make sure you are actually compiling for ARMv5 32-bits, verify that Dataset's project CMake outputs this line: 

`[INFO]: Compiler Flags: -marm`

You can compile for ARM in a Raspberry Pi or similar, using CMake and Make. We prefer to use a cross-compile toolchain. The instructions to setup cross-compilation [can be found here](https://blog.kitware.com/cross-compiling-for-raspberry-pi/).

### Build in a Raspberry Pi or similar

1. Download the sources from our git
2. Go to the directory containing the **Dataset** project.
3. Run CMake as follows:
`cmake -DCMAKE_BUILD_TYPE=Debug -G "CodeBlocks - Unix Makefiles" /path/containing/project`
4. Then run CMake build as follows: 
`cmake --build /path/containing/project/cmake-build-debug --target all -- -j 4`


### Build Coss-compilation
Once you have setup the cross-compilation:

1. Download the sources from our git
2. Go to the directory containing the **Dataset** project.
3. Run CMake as follows:
`cmake -DCMAKE_BUILD_TYPE=Debug -G "CodeBlocks - Unix Makefiles" /path/containing/project`
4. Then run CMake build as follows: 
`cmake --build /path/containing/project/cmake-build-debug --target all -- -j 4`


