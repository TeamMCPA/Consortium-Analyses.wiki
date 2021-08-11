**Introduction**
This toolbox provides two options for co-registration: users can choose to coregister channels to regions of interest in the brain, or they can coregister channels to voxels. In both cases, co-registration is done by creating a transformation matrix of size C x F, where C represents the number of channels and F represents the number of features the user is coregistering to (features would be regions of interest or voxels).

The transformation matrix is made using the function create_transformation_matrix. This transformation matrix is then used to convert channels into features when extracting trials from the hemoglobin data (see MCP_get_subject_events). If no transformation matrix is created by the user, the cross validation functions will automatically create an identity matrix instead (see parse_inputs). 


**Examples**

_Co-registering to ROIs_

To co-register to ROIs, use the function: mapChanneltoROI

```
convert_to_ROI = true; % this should be set to true if running co-registration. If you would like to overwrite the co-registration and convert back to channel space, set this flag to false and re-run create_transformation_matrix
for subj_idx = 1:N
    for session_idx = 1:length(MCP_data(subj_idx).Experiment.Runs)

        pathname_to_channel_locations = ['define your path up to the folder the channel locations are in'];
        name_of_file_containing_channels = 'POS.mat';
        proportional_assignment = false; % if false: assigns channels to the 1 nearest ROI, if true: proportionally assigns channels to ROIs
        
        MCP_data(subj_idx) = create_transformation_matrix(MCP_data(subj_idx), convert_to_ROI, pathname_to_channel_locations, name_of_file_containing_channels, brain_atlas, areas_to_coregister_to, session_idx, proportional_assignment, @mapChanneltoROI);
    end
end
```


_Coregistering to Voxels_

Coregistration to voxels requires Nifti code, which can be downloaded [here](https://nifti.nimh.nih.gov/). To coregister to voxels, use the function: mapChanneltoVoxel

```
nii = load_nii('avg152T1_LR_nifti.nii');
convert_to_ROI = true;
for subj_idx = 1:N
    for session_idx = 1:length(MCP_data(subj_idx).Experiment.Runs)

        pathname_to_channel_locations = ['path to folder containing channel locations'];
        proportional_assignment = false;
        name_of_file_containing_channels = 'POS.mat';

        MCP_data(subj_idx) = create_transformation_matrix(MCP_data(subj_idx), convert_to_ROI, pathname_to_channel_locations, name_of_file_containing_channels, nii, [], session_idx,proportional_assignment,@mapChanneltoVoxelprop);

       
    end
end
```


**Links to each functions' documentation**
* [create_transformation_matrix](https://github.com/TeamMCPA/Consortium-Analyses/wiki/create_transformation_matrix)
* [mapChanneltoVoxel](https://github.com/TeamMCPA/Consortium-Analyses/wiki/mapChanneltoVoxel)
* [mapChanneltoROI](https://github.com/TeamMCPA/Consortium-Analyses/wiki/mapChanneltoROI)

