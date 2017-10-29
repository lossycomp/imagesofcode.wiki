We used four python scripts to run compression improvements transformations:

These can be found [here](https://github.com/lossycomp/imagesofcode/tree/master/semantic_codec/compressor)

- **huffman.py**: Transforms a ARMv5-32 bit program to improve the compression obtained using Huffman encoding.
- **rle.py**: Transforms a ARMv5-32 bit program to improve the compression obtained using RLE encoding.
- **lz77.py**: Transforms a ARMv5-32 bit program to improve the compression obtained using LZ77 encoding.
- **truncation.py**: Transforms a ARMv5-32 bit program to truncate instructions to 28 bits.

## Installing dependencies.

All of our scripts depends on the CAPSTONE and DARM decompilers. CAPSTONE python bindings are installed by default when installing CAPSTONE dev libraries. Instructions on how to install CAPSTONE [can be found here](http://www.capstone-engine.org/documentation.html)

We have already compiled DARM for Ubuntu Linux. However, if you are in a different SO:

1. Download [the source code here](https://github.com/jbremer/darm)
2. Open a console, go to the dir containing the sources and type `make`.
3. Copy the resulting librares to the `libs` folder of the Python scripts folders.