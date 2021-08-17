visualize the final test and training models

**Inputs:**
* training_matrix: (dis)similarity matrix for training model
* model_labels: training model labels
* test_matrix: (dis)similarity matrix for test model
* test_labels: test model labels

**Returns:** visualization of the test and train models

**Examples**

This function is run inside of rsa_classify. To produce these visualizations, set the verbose flag in the opts struct to 1

```
opts = struct;
opts.verbose = 1; % setting this value to 1 will produce these plots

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