Basic visualisation of a single [wave](../Data/nerve_recording.mat) saved from [models.nerve_recording](../Models/nerve_recording.m) or [models.ECAP_recording](../Models/ecap_recording.m). 

[plots.view_wave_raster](view_wave_raster.m) shows a nicer (but still fairly elementary) visualisation of the same data. Running with no input arguments prompts you to select a waves file and uses the default options. Part of package [+plots](../Plots/Overview). 

## Options
- `-f [list]` if wave includes multiple fascicles, sum across which fascicles? (Default: sum across all)
- `-roi [tMin tMax]` set display ROI, default is ±40 ms.
- `-pair [list]`, `-chan [list]`, `-elec [list]` define electrode montages, default is sequential bipolar pairs e.g. for a 4-electrode input file, default is `[1 2; 3 4]`.
- `-zscale [val]` separation between wave baselines, scaled by wave Vpp
- `-trend` include linear trend in wave display, otherwise linear trend is removed using tools.detrend_wave

## Example
![plots_preview_wave](uploads/dee67536777ce6cb2c751c6c23233a18/plots_preview_wave.png)