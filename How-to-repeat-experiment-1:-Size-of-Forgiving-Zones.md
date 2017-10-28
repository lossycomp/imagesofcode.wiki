To repeat experiment 1, you may follow these steps:

1. Compile **ElfModifier** program. [See here how](https://github.com/lossycomp/imagesofcode/wiki/How-to-compile-the-programs-used-in-our-experiments)
2. Select any program in our dataset. 
3. Run the following command `elfmodifier dataset_program /output/folder`. This will create a group of modified programs and store them in the output folder.
4. To run all programs and obtain the differences in output. Run the `run_all.sh` script
5. To collect wich programs produced a different output than the original you might use the `comparefiles.py`. This script will compare the output of the original program with all the outputs produced by the all modified programs.
 
