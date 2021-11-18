Reads an input file (such as [example.json](https://gitlab.unimelb.edu.au/lab-keast-osborne-release/ViNERS/-/blob/master/source-data/example.json)) and outputs the GMSH template code necessary to create the electrode geometry. Currently only handles planar rectangular, circular, and cylindrical (e.g cuff) electrodes. 

Called by [~/source/array/planar-array.geo.template](https://gitlab.unimelb.edu.au/lab-keast-osborne-release/ViNERS/-/blob/master/source-data/array/planar-array.geo.template)
via [tools.make_from_template](../Tools/make_from_template.m).