Takes input into cross validation wrappers and creates a struct storing all parameters needed for classification

_general parameters_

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
* permutation_test: true or false (default false) on whether this is a permutation test. If true, group labels will be randomly shuffled. 

_scaling parameters_
* scale_function: function handle for how to scale the data. Default:
minMax_scale
* minMax: what min and max to set the data to if using min max scaling. Default: [0,1]
* scale_data: option to perform some for of feature scaling. Defualt: false
* scale_withinSessions: if we do norm data, this allows the user to choose
if we norm within individual sessions or across a participants session.
It is only valid to norm across sessions for
nfold_classify_ParticipantLevel. Default: true

_within subjects only parameters_

* approach: 'loo' for leave one session out or 'kf' for k-fold. Default is 'loo'
* randomized_or_notrand: randomize trials before splitting up data into sections for k-fold. Default: 'notrand' 
* test_percent: for k-fold, what percent of data should be held out. Default: .2
* randomsubset: should we over or undersample the data. Will not perform resampling if left empty (which is default). Otherwise, set this value to the number of total trials you'd like to have in the full sample. For example, if you have 240 trials per participant and want to undersample this to 200, set randomsubset to 200.
* 'balance_classes': for k-fold, should we ensure classes are balanced across folds? Default: true

_generalization specific parameters **Important to include!**_
* cond_key: aligns exemplars (e.g., baby1 & baby2) with their category labels (baby)
* test_marks: items to be tested. For example, if test_marks includes 'baby1' and 'cat1', then the training set will use 'baby2' and 'cat2'


**Created by:** Anna Herbolzheimer and Ben Zinszer 2019

updated by Anna Herbolzheimer summer 2020