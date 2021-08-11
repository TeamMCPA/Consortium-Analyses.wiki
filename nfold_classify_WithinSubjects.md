function to classify sessions from individual participants

n-fold within subjects cross-validation for n subjects with m sessions
to classify individual sessions' average response patterns.


This wrapper allows the user to choose if
features will be averaged within-participants to produce a single
participant-level observation or if individual events will be preserved.
If the featuers are averaged within-participants, the training set
is constrained to the number of participants minus 1. Otherwise the
training set will be (participants - 1) * (number of instances of an
object).

The only required input is an MCP data structure. However, this function has a wide range of customizable parameters, including:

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

_within subjects only parameters_

* approach: 'loo' for leave one session out or 'kf' for k-fold. Default is 'loo'
* randomized_or_notrand: randomize trials before splitting up data into sections for k-fold. Default: 'notrand' 
* test_percent: for k-fold, what percent of data should be held out. Default: .2
* randomsubset: should we over or undersample the data. Will not perform resampling if left empty (which is default). Otherwise, set this value to the number of total trials you'd like to have in the full sample. For example, if you have 240 trials per participant and want to undersample this to 200, set randomsubset to 200.
* 'balance_classes': for k-fold, should we ensure classes are balanced across folds? Default: true


**Examples**

```
% define options for classifier
opts = struct;
opts.pairwise = true;
opts.exclusive = true;
opts.verbose = 0;
opts.weighted_average = false;
opts.metric = 'spearman';

% run leave-one-session-out cross validation
results = nfold_classify_WithinSubjects(...
        MCP_data,...
        'baseline_window',[-5,0],...                % Baseline window to average and subtract from the time window
        'time_window',[3,8],...                     % Time window to analyze (in sec)
        'conditions',conds,...                      % Conditions to include (the named ones, not m1-m8)
        'summary_handle',@nanmean,...               % Which function to use to summarize data to features
        'test_handle',@rsa_classify,...             % Which classifier to call (also can have opts_struct)
        'verbose',true,...                          % Report on-screen progress (slows down large jobs)
        'opts_struct', opts,...
        'approach', 'loo');

% run k-fold cross validation
results = nfold_classify_WithinSubjects(...
        MCP_data,...
        'baseline_window',[-5,0],...                % Baseline window to average and subtract from the time window
        'time_window',[3,8],...                     % Time window to analyze (in sec)
        'conditions',conds,...                      % Conditions to include (the named ones, not m1-m8)
        'summary_handle',@nanmean,...               % Which function to use to summarize data to features
        'test_handle',@rsa_classify,...             % Which classifier to call (also can have opts_struct)
        'verbose',true,...                          % Report on-screen progress (slows down large jobs)
        'opts_struct', opts,...
        'scale_data', true,...
        'scale_function', @standardize_data...      % specify using standardization, or else the function will perform min max scaling
        'approach', 'kf',...
        'test_percent', .3...                       % hold out 30% of data on each fold
        );


% run k-fold cross validation with oversampling
results = nfold_classify_WithinSubjects(...
        MCP_data,...
        'baseline_window',[-5,0],...                % Baseline window to average and subtract from the time window
        'time_window',[3,8],...                     % Time window to analyze (in sec)
        'conditions',conds,...                      % Conditions to include (the named ones, not m1-m8)
        'summary_handle',@nanmean,...               % Which function to use to summarize data to features
        'test_handle',@rsa_classify,...             % Which classifier to call (also can have opts_struct)
        'verbose',true,...                          % Report on-screen progress (slows down large jobs)
        'opts_struct', opts,...
        'scale_data', true,...
        'scale_function', @standardize_data...      % specify using standardization, or else the function will perform min max scaling
        'approach', 'kf',...
        'test_percent', .3...                       % hold out 30% of data on each fold
        'randomsubset', 350...
        );

```
