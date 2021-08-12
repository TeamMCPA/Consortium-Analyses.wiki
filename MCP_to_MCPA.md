MCP_TO_MCPA Converts MCP format data to MCPA_struct for analysis
The function is called with the following arguments:
MCP_to_MCPA(mcp_multiple, incl_subjects, incl_features, incl_channels, time_window, baseline_window, hemoglobin)

**Input**
* mcp_multiple: An customized MCP struct that contains all data for the 
analysis. Using MCP struct to store data can unify the way that data are 
stored in the struct. Enter either a struct in the current workspace or
a path+filename of an *.mcp file. (Multiple MCP files can be entered as a
cell array containing path+filename in each cell.)
* incl_subjects: a vector of indices for subjects to include in the
analysis. Importantly the subject numbers correspond to the index in the
struct array (e.g., MyData([1 3 5]) not any other subject number
assignment. Use [] to just get all subjects.
* incl_features: a vector of indices for features to include in the
analysis. Only the feature's position in the MCP struct matters, that is,
the column it refers to in the Transformation_Matrix and not any other
feature number assignment. Use [] to get all features.
* incl_channels: a vector of indices for features to include in the
analysis. Again, only the channels's position in the MCP struct matters,
(the row number in Transformation_Matrix and--equivalently--the column
number in the Hb_data. If channels are features, this line is redundant,
but if you are using a different feature-space (e.g., Brodmann's areas)
and want to delete a single noisy channel from the calculation, you can
use incl_features to include all features/regions, and incl_channels to
exclude the noisy channels specifically from participating in the
computation of the features. Use [] to get all channels.
* time_window: defined in number of seconds. If two subjects have different
sampling frequencies, the same time window will be searched (except for
rounding error of first and last samples). Time window can be specified
as either [start, end] or [start : end] since only first and last times
are used. Default (use []) is [0,20] sec.
* baseline_window: defined in number of seconds. If one baseline value is
provided, data will be baselined on that point (e.g., at t=0 s). If two
baseline values are provided, data will be baselined on the mean in that
window (e.g., [-5 0] -> average level in time window -5 to 0 s). If NaN
is provided, baselining will be skipped. Default (no value provided) 
baseline is range [-5, 0] sec from stimulus marker.
* hemoglobin: a char-type input, either 'Oxy', 'Deoxy', or 'Total'
indicating what species of Hemoglobin to use. Default is 'Oxy'

**Output** 

The function will return a new struct containing some metadata and the
multifeature patterns for each participant and condition.

**Created by:**

Chengyu Deng & Benjamin Zinszer 5 may 2017
revised bdz 26 oct 2018
expanded & revised by Anna Herbolzheimer 2019-2020