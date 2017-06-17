Binary Segmentation Stack is needed for the 3D visual proximity analysis. The file consists of the binary segmentation stack  where the structure of interest (e.g. astrocyte, astrocytic mitochondria, or glycogen
granules structures) is encoded with a value of one, otherwise with a value of zero. This file is then converted into a single raw file using ImageJ.

1. To convert a segmentation stack images to binary format, a MATLAB script can be used, a sample code can be found [here](https://github.com/haneensa/Abstractocyte/blob/master/scripts/binaryStack_guassianBlur3D.m).

2. The framework takes as input a RAW file. Therefore, the images binary stack can be converted into a RAW file using an imageJ plugin script, a sample code can be found [here](https://github.com/haneensa/Abstractocyte/blob/master/scripts/ImageJ_plugin_png_to_raw.ijm).