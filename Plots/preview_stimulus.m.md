Preview stimulus waveform for [models.nerve_stimulation](../Models/nerve_stimulation.m) and [models.axon_thresholds](../Models/axon_thresholds.m). Part of package [+plots](../Plots/Overview).

By default waveforms are specified in the interval ±1, and this normalised profile is multiplied by the stimulus amplitude (in mA) and the extracellular potential (in mV / mA, generated using [models.nerve_anatomy](../Models/nerve_anatomy.m) to determine the stimulus as experienced by the axon. 

## stimulus structure syntax
default values, bipolar biphasic E12 stimulus:
```
stimulus.t = [30 30.1 30.15 30.25];
stimulus.p = [ 1 -1; 0 0; -1 1; 0 0];
stimulus.a = (current levels in mA)
```
at each time-point in `stimulus.t`, the stimulus current through each of the first `nE` electrodes is set to the corresponding row from `nT x nE` stimulus pattern matrix `stimulus.p`. For [models.nerve_stimulation](../Models/nerve_stimulation.m) **only**, the stimulus currents specified in `stimulus.a` (which can also be expressed in bionics CL notation) are used. 

## Default stimulus waveform:
 ![plots_preview_stimulus](uploads/56ed0ba962f47d52eae63aee73af9c03/plots_preview_stimulus.png)