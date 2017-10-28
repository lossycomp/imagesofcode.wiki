To repeat experiment 2 of the paper, you may follow the next steps:

1. Compile the **ElfServerRunner** program. [Here is how](https://github.com/lossycomp/imagesofcode/wiki/How-to-compile-the-programs-used-in-our-experiments).

2. Compile the **ElfToText** program. [Here is how](https://github.com/lossycomp/imagesofcode/wiki/How-to-compile-the-programs-used-in-our-experiments).

3. Copy ElFServerRunner to a folder in an ARM computer (we did so in a Raspberry Pi) connected to the network.

4. Copy all the programs in our dataset to the same folder were ElfServerRunner is.

5. Run the ElFServerRunner in an ARM computer (we did so in a Raspberry Pi) connected to the network. Using the following command `./elfserverrunner`

6. Disassemble any program of our dataset using ElfToText using the following command `./elftotext datset_program datset_program.disam`. The result will be a text file. Is very important to name the output file equal to the input with the added `.disam` extension. This is how the ElfServerRunner knows which program to transform. This step can be done on any computer, not necessarily in an ARM one.

7. Select a transformation script (`huffman.py`, `rle.py`, `lz77.py`, `truncation.py`) and pass as input to the script the resulting file from step 4 and the IP address of the ARM computing running the ElFServerRunner. This step can be done on any computer, not necessarily in an ARM one.


8. Wait.

9. Wait.

10. Wait.

11. After the termination of the script, the resulting transformed program should be stored in the ARM computer.

12. Decompile the resulting transformed program using ElfToText and feed it together with the original decompiled program to `huffman_comparer.py` if you are using `huffman.py`, to `rle_comparer.py` if you are using `rle.py` and so on. This will tell you the difference between ratio of compression of both programs.
