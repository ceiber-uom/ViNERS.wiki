Visualisation of a single [wave](../Data/nerve_recording.mat) saved from [models.nerve_recording](../Models/nerve_recording.m) or [models.ECAP_recording](../Models/ecap_recording.m). Nicer view than [plots.preview_wave](preview_wave.m). This visualisation was used to generate figure 3 for [Eiber et al (2020)](https://doi.org/10.1109/embc44109.2020.9175921). Running with no input arguments prompts you to select a waves file and uses the default options. 

Part of package [+plots](../Plots/Overview). 

## Options
- `-f [list]` if wave includes multiple fascicles, sum across which fascicles? (Default: sum across all)
- `-roi [tMin tMax]` set display ROI, default is ±40 ms.
- ~~`-pair [list]`, `-chan [list]`, `-elec [list]` define electrode montages, default is sequential bipolar pairs e.g. for a 4-electrode input file, default is `[1 2; 3 4]`.~~ TODO actually implement this
- `-dy [val]` separation between wave baselines, scaled by wave Vpp
- `-trend` include linear trend in wave display, otherwise linear trend is removed using tools.detrend_wave

## Example
![plots_view_wave_raster](uploads/ca93a16511dadb978673b603e5a15560/plots_view_wave_raster.png)

## Todo
Does not currently support variable recording electrodes, this needs to be fixed! 

