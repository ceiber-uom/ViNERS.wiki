
Plots.compare_sensitivity produces a comparison of the electrode sensitivity functions (or extracellular potentials, or activating functions) across several `eidors~\sensitivity.mat` files, as experienced by an axon at the centre of fascicle 1. See also [plots.view_sensitivity](view_sensitivity.m) and [plots.sensitivity_section](sensitivity_section.m). Part of package [+plots](../Plots/Overview).

![plots_compare_sensitivity](uploads/0973e720d0e2e98bb1d589455effe411/plots_compare_sensitivity.png)

## Additional options: 
- `-bi` use bipolar electrode montage for recording sensitivity
- `-af` display computed activating function (Rattay 1999)
- `-mf` make multi-fascicle section figure even if nF = 1
- `-hw` show spatial widths in multi-fascicle figure
- `-f [list]` set fascicles to display, default fascicle 1.
- `-e [list]` set electrodes to display.


