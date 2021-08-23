Before running classification, data will need to be stored in an mcp struct. Nirs files can be organized into this formation using build_MCP. This mcp struct can then be saved to your workspace for future analyses.

```
MCP_struct = build_MCP(...
    nirs_files,...                                      % the filenames
    subjects,...                                        % subject IDs
    repmat({'shimadzu139'},length(subjects),1),...      % probe IDs
    's');                                               % field for stims

save('MCP_datafile.mcp', '-mat', 'MCP_struct');
```


Once data is in an mcp struct and saved to your workspace, you can load it up again any time using the command:

```
load('MCP_datafile.mcp', '-mat')
```

This should create a variable in your workspace named MCP_struct. By default, conditions in this file are integer names based on your nirs machine's triggers. To make analysis more convenient, these can be renamed with their corresponding experimental conditions by running MCP_relabel_stimuli. Let's say we have four conditions in our experiment: ball, cup, shoe, and spoon, and we want to rename the integer labels to correspond with these labels:

```
cond_names = {'ball', 'cup','shoe','spoon'}; % be sure the order of conditions in this array align with the order from the triggers in the stimulus matrix

for old_mark = 1:length(cond_names)
    MCP_struct = MCP_relabel_stimuli(MCP_struct,old_mark,cond_names{old_mark},0);
end
```

If you navigate to MCP_struct.Experiment.Conditions.name, the new conditions names should be visible in that array.

Now we're ready for classification. Let's run a leave-one-subject-out cross validation using representational similarity analysis to classify the data.

```
results = nfold_classify_ParticipantLevel(...
    MCP_struct,...                                                                  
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
    MCP_struct,...                                                                  
    'test_handle',@rsa_classify,...
    'opts_struct', opts...            
    );

```

At this point we'd have an idea of how well we can classify on channels, but what if we wanted to classify on certain regions of interest? We can coregister our channels to regions of interest to do this. The first step would be to make a matrix indicating which channels lie in which region of interest. We'll do this with the function create_transformation_matrix:

```
convert_to_ROI = true; % this should be set to true if running co-registration. If you would like to overwrite the co-registration and convert back to channel space, set this flag to false and re-run create_transformation_matrix
for subj_idx = 1:N
    for session_idx = 1:length(MCP_struct(subj_idx).Experiment.Runs)

        pathname_to_channel_locations = ['define your path up to the folder the channel locations are in'];
        name_of_file_containing_channels = 'POS.mat';
        proportional_assignment = false; % if false: assigns channels to the 1 nearest ROI, if true: proportionally assigns channels to ROIs
        
        MCP_struct(subj_idx) = create_transformation_matrix(MCP_struct(subj_idx), convert_to_ROI, pathname_to_channel_locations, name_of_file_containing_channels, brain_atlas, areas_to_coregister_to, session_idx, proportional_assignment, @mapChanneltoROI);
    end
end
```

Then we can run the classifier as usual:

```
opts = struct;
opts.pairwise = true;
opts.metric = 'euclidean';

coregistered_results = nfold_classify_ParticipantLevel(...
    MCP_struct,...                                                                  
    'test_handle',@rsa_classify,...
    'opts_struct', opts...            
    );
```




**Full Analysis:**

```
% build the mcp file
MCP_struct = build_MCP()
save('MCP_datafile.mcp', '-mat', 'MCP_struct'); % save to your workspace


% load in the data (if not already in workspace)
load('MCP_datafile.mcp', '-mat')

% relabel condition names
cond_names = {'ball', 'cup','shoe','spoon'}; 
for old_mark = 1:length(cond_names)
    MCP_struct = MCP_relabel_stimuli(MCP_struct,old_mark,cond_names{old_mark},0);
end

% begin classification
results = nfold_classify_ParticipantLevel(...
    MCP_struct,...                                                                  
    'test_handle',@rsa_classify,...            
    );


% create a classification options struct with newly specified parameters.
opts = struct;
opts.pairwise = true;
opts.metric = 'euclidean';

% include those new parameters in the cross validation
results = nfold_classify_ParticipantLevel(...
    MCP_struct,...                                                                  
    'test_handle',@rsa_classify,...
    'opts_struct', opts...            
    );


% now try with coregistration

convert_to_ROI = true; % this should be set to true if running co-registration. If you would like to overwrite the co-registration and convert back to channel space, set this flag to false and re-run create_transformation_matrix
for subj_idx = 1:N
    for session_idx = 1:length(MCP_struct(subj_idx).Experiment.Runs)

        pathname_to_channel_locations = ['define your path up to the folder the channel locations are in'];
        name_of_file_containing_channels = 'POS.mat';
        proportional_assignment = false; % if false: assigns channels to the 1 nearest ROI, if true: proportionally assigns channels to ROIs
        
        MCP_struct(subj_idx) = create_transformation_matrix(MCP_struct(subj_idx), convert_to_ROI, pathname_to_channel_locations, name_of_file_containing_channels, brain_atlas, areas_to_coregister_to, session_idx, proportional_assignment, @mapChanneltoROI);
    end
end

opts = struct;
opts.pairwise = true;
opts.metric = 'euclidean';

coregistered_results = nfold_classify_ParticipantLevel(...
    MCP_struct,...                                                                  
    'test_handle',@rsa_classify,...
    'opts_struct', opts...            
    );

```