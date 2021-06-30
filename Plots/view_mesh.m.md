
`function plots.view_mesh(filename or EIDORS model, ...)`

Display the mesh and array geometry. Elaboration on EIDORS [show_fem](http://eidors3d.sourceforge.net/doc/eidors/graphics/matlab/show_fem.html). Part of package [+plots](../Plots/Overview).

![plots_view_mesh](uploads/4f52805d2bcc3e37de6234bc9b664429/plots_view_mesh.png)

## Usage:
- `-fascicle` shows fascicles in blue (changed from `-no-f`), as shown above.
- `-animate` animates each named object from GMSH
- `-no-elec` hides electrodes (if relevant)
- `-no-pdms` hides electrode array carrier (if relevant)
- `-section` makes a transverse section though the mesh (untested)
- `-xy` and `-yz` rotate to show the specified orientation


See also [models.nerve_anatomy](Models/nerve_anatomy.m) and [+mesh](Mesh/Overview)





