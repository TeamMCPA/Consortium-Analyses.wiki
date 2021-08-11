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