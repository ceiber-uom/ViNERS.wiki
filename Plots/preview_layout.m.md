preview visualisation for the output of [models.electrode_array](../Models/electrode_array.m), which is used by [mesh.insert_gmsh_electrodes](../Mesh/insert_gmsh_electrodes.m) and [models.nerve_anatomy](../Models/nerve_anatomy.m). Part of package [+plots](../Plots/Overview). 

Shows and numbers each electrode. This visualisation can be modified using the following flags: 
- `-t` Transpose
- `-o` Show electrode carrier outline (uses `opts.array.CarrierOutline` and optionally `opts.array.CarrierOutline2` or default values from ([Payne 2020](https://doi.org/10.3389/fnins.2020.619275))

Default electrode pattern: 
![plots_preview_layout](uploads/e9b8ce07415a9706bda299c4883fecf2/plots_preview_layout.png)