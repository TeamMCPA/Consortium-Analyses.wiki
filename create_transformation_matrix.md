create a transformation matrix for each subjects' sessions

**input:**

mcp_struct: mcp data structure for one participant
convert_to_ROI: true or false of whether we want ROI space or
channel space
pos_pathname: path to where that participant's session probe location data can be found
probe_loc_file: name of file where that session's probe locations are
stored 
ROIdatabase: database with MNI coordiantes where ROIs can be found
areas: name of ROIs to co-register to as they appear in MNI database
use_proportional: use proportional assignment instead of assinging one channel to one ROI
mapping_function: function used to map channels into ROIs or voxels


**output**

an MCP struct for a single participant containing a new field in mcp_struct.Experiment.Runs called 'Transformation_Matrix'

**Examples**

_Co-registering to ROIs_

To co-register to ROIS, use the function: mapChanneltoROI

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