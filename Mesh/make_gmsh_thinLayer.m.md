
# [mesh.make_gmsh_thinLayer](https://gitlab.unimelb.edu.au/lab-keast-osborne-release/ViNERS/-/blob/master/+mesh/make_gmsh_thinLayer.m)

`eidors_model = make_gmsh_thinLayer(filename, layer_thicknesses, ... )` reads a gmsh .geo file and add thin-layers for perineurial sheaths around fascicles (and possibly other uses). `make_gmsh_thinLayer` can also override the GMSH object names using the syntax `-name {thing:thing thing:thing ...}`


## See also
- [models.nerve_anatomy](../Models/nerve_anatomy.m)
- [mesh.get_perineurium_thickness](get_perineurium_thickness.m)
- [mesh.insert_gmsh_fascicles](insert_gmsh_fascicles.m)
