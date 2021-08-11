model_based_classify_ParticipantLevel takes an MCP struct and performs
RSA classification for n subjects to classify individual
participants' average response patterns using a semantic model. This wrapper assumes that
features will be averaged within-participants to produce a single
participant-level observation. 

The only required input is an MCP data structure, data to be used for a semantic model, and all the labels for the semantic model. The semantic model should be size C x C, where C = number of categories. The labels should be a cell array of length C, and the labels order should also match the order of the model matrix. 


This function also has a wide range of customizable parameters, including:

* MCP_struct: either an MCP-formatted struct or the path to a Matlab file
(.mat or .mcp) containing the MCP_struct.
* incl_channels: channels to include in the analysis. Default: all channels
* incl_features: features to include in the analysis. Default: all features
* incl_subjects: index of participants to include. Default: all participants
* baseline_window: [onset, offset] in seconds. Default [-5,0]
* time_window: [onset, offset] in seconds. Default [2,6]
* conditions: cell array of condition names / trigger #s. Default: {1,2}
* summary_handle: function handle (or char of function name) to specify how
time-x-feature data should be summarized into features. Default: nanmean
* setsize: number of features to analyze (for subset analyses) Default: all
* max_sets: if subsetting features, what is the maximum number of
combinations to test
* test_handle: function handle for classifier. Default: mcpa_classify
* opts_struct: contains additional classifier options. Default: empty struct
* verbose: logical flag to report status updates and results. Default: true
* scale_data: option to perform some for of feature scaling. Defualt: false
* scale_withinSessions: if we do norm data, this allows the user to choose
if we norm within individual sessions or across a participants session.
It is only valid to norm across sessions for
nfold_classify_ParticipantLevel. Default: true
* scale_function: function handle for how to scale the data. Default:
minMax_scale
* minMax: what min and max to set the data to if using min max scaling. Default: [0,1]
* summarize_dimensions: what dimensions and what order to summarize the
dimensions of mcpa patterns by. Default values are based on the classifier 
types and can be found in recommend_dimensions
* final_dimensions: what dimensions should the data be in when entering the
classifier. Default values are based on the classifier types and can be found 
in recommend_dimensions
* hemoglobin: what type of hemoglobin species to use. Options: 'Oxy',
'Deoxy', 'Total', or any combination of those, enetered as 'Oxy+Deoxy'.
Default: 'Oxy'.
* suppress_warnings: choose not to view warnings about how data is
transformed (warnings only appear if relying on default values).


**Examples**

```
 results = model_based_classify_ParticipantLevel(...
        MCP_data,... 
        semantic_model,...
        semantic_model_labels,...
        'baseline_window',[-5,0],...                % Baseline window to average and subtract from the time window
        'time_window',[3,8],...                     % Time window to analyze (in sec)
        'conditions',conds,...                      % Conditions to include (the named ones, not m1-m8)
        'summary_handle',@nanmean,...               % Which function to use to summarize data to features
        'test_handle',@rsa_classify,...             % Which classifier to call (also can have opts_struct)
        'verbose',true,...                          % Report on-screen progress (slows down large jobs)
        'opts_struct', opts);

```