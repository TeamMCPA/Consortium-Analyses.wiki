create a visualization of the (dis)similarity matrix for each subject and each session

**inputs:** 
* model data: feature matrix for training data (condition x feature x session x subject)
* test_data: feature matrix for test data (condition x feature x session x subject)
* model_mat: similarity matrices for model data (condition x condition x session x subject)
* test_mat: similarity matrices for test data (condition x condition x session x subject)

**returns:** a figure containing the (dis)similarity matrix for each subject and
         each session


**Examples**

This function is run inside of rsa_classify. To produce these visualizations, set the verbose flag in the opts struct to 2

```
opts = struct;
opts.verbose = 2; % setting this value to 2 will produce these plots

nfold_category_results = nfold_classify_ParticipantLevel(...
    MCP_data,...                                % MCP data struct
    'baseline_window',[-5,0],...                % Baseline window to average and subtract from the time window
    'time_window',[0,5],...                     % Time window to analyze (in sec)
    'conditions',cond_names,...                 % Conditions to include (the named ones, not m1-m8)
    'summary_handle',@nanmean,...               % Which function to use to summarize data to features
    'test_handle',@rsa_classify,...             % Which classifier to call 
    'verbose',true,...                          % setting this verbose flag to true will print out timing information for the analysis
    'opts_struct', opts);                       % must pass in the opts struct or the classifier will use default opts (does not produce 
                                                % plots by default)

```