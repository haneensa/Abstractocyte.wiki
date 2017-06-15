To obtain skeletons of each anatomical object included in the dataset, we used Avizo’s
skeletonization module [1]. The process included the following:

1. To separate each object in the stack, a Matlab script was used [[code example](https://github.com/haneensa/Abstractocyte/blob/master/scripts/segmentationStack_object_separation.m)]. The goal was to generate an image stack for each object in a folder separately. 
2. An [ImageJ script](https://github.com/haneensa/Abstractocyte/blob/master/scripts/ImageJ_plugin_png_to_raw.ijm) was used as a plugin to convert the image stack per object into a single raw file; which was a necessary input format to automate skeletonization process in Avizo using time series data .
3. Finally, to automate the skeletonization process for hundreds of objects in Avizo, we used the TCL scripting language, [code sample](https://github.com/haneensa/Abstractocyte/blob/master/scripts/avizo_skeletonization_script.hx). 

Alternatively, a GPU-based framework, which can be found [here](https://github.com/vcg-thin-meshgen/Framework), that implements symmetric parallel and persistence thinning [2] can be used to extract the skeletons. The main drawback of this framework is that the output is encoded in a special compressed HDF5 format which then must be converted into a graph.

### Reference
[1] V. Group et al., “Avizo version 9.0,” Visual Science Group, 2017.

[2] Bertrand, Gilles, and Michel Couprie. "Isthmus based parallel and symmetric 3D thinning algorithms." Graphical Models 80 (2015): 1-15.