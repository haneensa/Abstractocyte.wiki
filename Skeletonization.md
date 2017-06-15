To obtain skeletons of each anatomical object included in the dataset, we used Avizo’s
skeletonization module [50]. First, we have used ImageJ [51] to separate each object
in the stack. Then, to automate the skeletonization process for hundreds of objects
in Avizo, we used the TCL scripting languague. This step took about 10 hours for
300 objects. Alternatively, a GPU-based framework [52] that implements symmetric
parallel and persistence thinning [53] can be used to extract the skeletons. The main
drawback of this framework is that the output is encoded in a special compressed
HDF5 [54] format which then must be converted into a graph