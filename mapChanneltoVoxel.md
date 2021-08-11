coregister channels to voxels

**Inputs**

n_chan = number of channels on nirs cap, not number included in analysis
nii = template nii file
pos = POS file that contains where the probes sat for a single
participant's session
areas = for this function, always set to []
use_proportional = true or false on whether voxels should be assigned proportionally

**Output**

a matrix of size: C x F where C = number of channels and F = number of features (brain regions). If co-registering to the one nearest voxel, the matrix elements will be 0’s or 1’s, with 1’s indicating which voxel the channel was assigned to. If co-registering portionally to voxels, elements will indicate what percent of the percent of channels are located in each voxel.