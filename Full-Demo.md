Before running classification, data will need to be stored in an mcp struct. Nirs files can be organized into this formation using build_MCP. This mcp struct can then be saved to your workspace for future analyses.

```
MCP_file = build_MCP(...
    nirs_files,...                                      % the filenames
    subjects,...                                        % subject IDs
    repmat({'shimadzu139'},length(subjects),1),...      % probe IDs
    's');                                               % field for stims

save('MCP_datafile.mcp', '-mat', 'MCP_file');
```


Once data is in an mcp struct and saved to your workspace, you can load it up again any time using the command:

```
load('MCP_datafile.mcp', '-mat')
```

This should create a variable in your workspace named MCP_file. By default, conditions in this file are integer names based on your nirs machine's triggers. To make analysis more convenient, these can be renamed with their corresponding experimental conditions by running MCP_relabel_stimuli. Let's say we have four conditions in our experiment: ball, cup, shoe, and spoon, and we want to rename the integer labels to correspond with these labels:

```
cond_names = {'ball', 'cup','shoe','spoon'}; % be sure the order of conditions in this array align with the order from the triggers in the stimulus matrix

for old_mark = 1:length(cond_names)
    MCP_file = MCP_relabel_stimuli(MCP_file,old_mark,cond_names{old_mark},0);
end
```

If you navigate to MCP_file.Experiment.Conditions.name, the new conditions names should be visible in that array.

Now we're ready for classification. Let's run a leave-one-subject-out cross validation using representational similarity analysis to classify the data.

```
results = nfold_classify_ParticipantLevel(...
    MCP_data,...                                                                  
    'test_handle',@rsa_classify,...            
    );
```

The above code will run this analysis using the toolbox's default cross validation parameters (which can be found [here](https://github.com/TeamMCPA/Consortium-Analyses/wiki/parse_inputs) and default classifier parameters (which can be [found here](https://github.com/TeamMCPA/Consortium-Analyses/wiki/validate_classification_options_input)).

Let's say instead of running non-pairwise classification, we wanted to run pairwise classification. Let's also see if the euclidean distance is a better comparison metric than the default spearman correlation. We could create a classification options struct to do this:

```
% create a classification options struct with newly specified parameters.
opts = struct;
opts.pairwise = true;
opts.metric = 'euclidean';

% include those new parameters in the cross validation
results = nfold_classify_ParticipantLevel(...
    MCP_data,...                                                                  
    'test_handle',@rsa_classify,...
    'opts_struct', opts...            
    );

```


**Full Analysis:**

```
% build the mcp file
MCP_file = build_MCP()
save('MCP_datafile.mcp', '-mat', 'MCP_file'); % save to your workspace


% load in the data (if not already in workspace)
load('MCP_datafile.mcp', '-mat')

% relabel condition names
cond_names = {'ball', 'cup','shoe','spoon'}; 
for old_mark = 1:length(cond_names)
    MCP_file = MCP_relabel_stimuli(MCP_file,old_mark,cond_names{old_mark},0);
end

% begin classification
results = nfold_classify_ParticipantLevel(...
    MCP_data,...                                                                  
    'test_handle',@rsa_classify,...            
    );


% create a classification options struct with newly specified parameters.
opts = struct;
opts.pairwise = true;
opts.metric = 'euclidean';

% include those new parameters in the cross validation
results = nfold_classify_ParticipantLevel(...
    MCP_data,...                                                                  
    'test_handle',@rsa_classify,...
    'opts_struct', opts...            
    );


```