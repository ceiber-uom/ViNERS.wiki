
# [models.axon_sfap](https://gitlab.unimelb.edu.au/lab-keast-osborne-release/ViNERS/-/blob/master/+models/axon_sfap.m)

models.axon_sfap computes single-fibre action potential magnitudes for every axon in an input population (generated using [models.axon_population](axon_population.m). models.axon_sfap requires a sensitivity field (generated using [models.nerve_anatomy](nerve_anatomy.m)) and membrane current profiles (generated using [models.membrane_currents](membrane_currents.m), and is structurally similar to [models.nerve_recording](nerve_recording.m), [models.ECAP_recording](ecap_recording.m), and [plots.inner_product](../Plots/inner_product.m). Output data is saved to `sfap~\`[sensitivity (name).mat](../Data/axon_sfap.mat) and can be displayed using [plots.view_sfap](../Plots/view_sfap.m). 

In addition to `'name', value` syntax, models.axon_sfap accepts an options structure; the fields of `options.sfap` are treated as additional input arguments (see [tools.opts_to_args](../Tools/opts_to_args.m)). 

The output SFAP wave is in units of:
```math
SFAP (\mu V) = \frac{I (nA)}{4 \pi \text{sigma} (\Omega / m) \text{distance} (mm)}
```
The mm and the nA cancel to yield µV, so no further conversion is necessary. 

models.axon_sfap is part of package [+models](models/Overview)

## Core Syntax: 
- `-file 'sensitivity*.mat'` : specify spatial sensitivity function (generated using [models.nerve_anatomy](nerve_anatomy.m))
- `-axons 'axons*.mat'` : specify axon population for SFAP calculation, defaults to newest axons file in `axons~/`
- `-currents [folder]` : specify root folder for membrane currents (generated using [models.membrane_currents](membrane_currents.m)), defaults to the folder `X` corresponding to `axons (X).mat`
- `-out` : specify output folder location (default: `sfap~/`)

## Additional options: 
- `-axon-t` : set 3D axon trajectories (not yet implemented, may interfere with -axons?)
- `-delta-xy [x y]` : displace axons by specified amount (in µm)
- `-no-parallel` : run in debug mode (without using the [parallel pool](https://au.mathworks.com/help/parallel-computing/index.html)). 
- `-recenter-peak [new_peak_x]`: shift simulated sensitivity peaks in space. Useful for the situation in which many electrodes of different designs were simulated in a single mesh. If `numel(new_peak_x) > 1`, modulo. 
- `-xy` : replace axon positions with a homogenous grid of axons. This is actually particularly useful with models.axon_sfap. The grid is based on the median axon for each class; this can be overridden with the additional arguments `-ad [myelinated axon diameter]`, `-gr [g-ratio]`, `-cd [unmyelinated axon diameter]`. If the argument `-xy-eidors` is passed, the axon grid ignores the nerve profile in the axons file and instead uses a grid based on the fascicle geometry in the sensitivity file. `-xy-quick` generates a smaller 1D sample and `-xy-resol [n_axons]` sets the grid resolution. 
- `-distortion` : apply a systemic distortion to the recorded velocities, temporal current width, and/or spatial current width (not tested in a long time). `-debug-distortion` illustrates the applied distortion. 
- `-ref [value]` reference x-axis value for 
- `-fs [rate, default 30 kHz]` set sampling rate for recorded SFAP
- `-time [value, default 20 ms]` set time ROI window for SFAP
- `-q`,`-quiet` : suppress most output to console. 
- `-debug-units` : set up the calculation and display axon trajectories against the fascicle, useful for debugging units issues. Synonym for `-preview`

