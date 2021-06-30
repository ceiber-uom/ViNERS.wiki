`plots.preview_spike(filename, ...)` is a basic viewer for the output of [models.nerve_stimulation](../Models/nerve_stimulation.m). 

## Syntax
- `-xy [coords]` select axon closest to specified coordinates
- `-xyc` select axon closest to middle of fascicle
- `-index [id]` select specified axon. (default: select median threshold axon)
- `-no-e` do not load [EIDORS file](../Data/eidors_stimulus.mat) or put electrode labels on plot
- `-stim [stim-filename]` use specified [EIDORS file](./Data/eidors_stimulus.mat)
- `-split` split stimulus levels into subplots and show one stimulus per row (example below). Can be finetuned using `-spp [overlap_fraction]` (default 2%) and `-spc [color]` default 90% light gray. 
- `-cv` plot diagonal line showing computed conduction velocity
- `-no-a` suppress generation of anatomy inset showing location of displayed axon in the fascicle.

## Example
![plots_preview_spike](uploads/ebafa3286d6c987013a0f4d986717e5f/plots_preview_spike.png)

## Example `-split`
![plots_preview_spike_split](uploads/952741e8140c875e320e6bba8aa73437/plots_preview_spike_split.png)