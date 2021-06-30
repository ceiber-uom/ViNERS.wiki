`plots.view_sfap` is the viewer for the output of [models.axon_sfap](../Models/axon_sfap.m). Like [plots.view_sensitivity](view_sensitivity.m), `plots.view_sfap` supports multiple visualisations depending on whether a single-fascicle or multiple-fascicle view is specified. Part of package [+plots](../Plots/Overview). 

## Syntax
- `-f [list]` set fascicles to display.
- `-e [list]` set electrodes to display.
- `-ty [class]` choose axon class to visualise for multiple fascicle figure. 
- `-bi` use bipolar electrode montage for recording sensitivity
- `-im` interpolate results to a heatmap image (Default: plot each axon). This is only useful if the SFAPs were generated using the `-xy` option. The resolution of the interpolated output image can be tuned using `-res [nPixels]`
- `-pk-q [val 0..1]` set quantile for Vpp calculation (default: 100% or 'true' Vpp)
- `-hz [ freq_lc freq_hc order]` apply [zero-phase](https://www.mathworks.com/help/signal/ref/filtfilt.html) [bandpass](https://www.mathworks.com/help/dsp/ref/fdesign.bandpass.html) filtering to displayed SFAP
- `-mf` make multi-fascicle section figure even if nF = 1
- `-q` quiet mode, less console output 
- `-dc`: visualise SFAP DC voltage(default: 

## Default (multiple fascicles) figure
![plots_axon_sfap](uploads/0476ebb1c000547b82782d7652084fb3/plots_axon_sfap.png)

## Interactive (single fascicle) figure 
![plots_axon_sfap_interactive](uploads/69b50a722f62f5131129d893f1021645/plots_axon_sfap_interactive.png)
This example was generated using `plots.preview_fascicles('-f',3,'-c',1)`
