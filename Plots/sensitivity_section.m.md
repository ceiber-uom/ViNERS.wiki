Plots.sensitivity_section is an alternative to [plots.view_sensitivity](view_sensitivity.m). 

Specifically, plots.sensitivity_section make 2d cross-sections of stimulation and recording sensitivity profiles and shows the mesh at the section plane for context. 


![plots_sensitivity_section](uploads/8137fcb086faac7299dec0a3c234ada6/plots_sensitivity_section.png)

## Syntax:
- `-chan [id]` or `-elec [id]`: set channel/electrode to visualise
- `-z [1.875 mm]` location of transverse section plane
- `-z 'auto'` uses the maximum extracellular potential
- `-y [0 mm]` location of longitudinal section plane (from fascicle centers)
- `-roi [0.2 mm]` - size of transverse view

CDE 24-Nov-2020 v0.3


