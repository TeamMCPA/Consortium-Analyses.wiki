nfold_generalize_ParticipantLevel takes an MCP struct and performs
n-fold cross-validation for n subjects to classify individual
participants' average response patterns to NOVEL stimuli. Training data
are obtained from n-1 leftout participants and using *only the non-test*
marker types for a given category. Test set data are the
non-intersecting set of marker types in the left-out participant. This
test is for generalization of a superordinate category.

Example: Category A (m1, m2) vs. Category B (m3, m4)
Training set will be CatA(m1) vs. CatB(m3) from n-1 participants
Test set will be CatA(m2) vs. CatB(m4) from the nth participant
After each such n-fold procedure, the marker types can be re-shuffled
between training and test sets.

Like nfold_classify_ParticipantLevel, this wrapper also assumes that
features will be averaged within-participants to produce a single
participant-level observation. Thus the training set is constrained to
the number of participants minus 1. Several parameters can be changed,
including which functions are used to generate features and what
classifier is trained.

Many parameters can be changed, including:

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

_generalization specific parameters **Important to include!**_
cond_key: aligns exemplars (e.g., baby1 & baby2) with their category labels (baby)
test_marks: items to be tested. For example, if test_marks includes 'baby1' and 'cat1', then the training set will use 'baby2' and 'cat2'

**Examples**

If your stimuli is not already labelled at the examplar level, first use MCP_relabel_stimuli to relabel conditions as their exemplar type. This will require have a matrix containing the exemplar order for the experiment. This matrix will be size t X N, where t = the number of trials in the experiment and N = the number of subjects.

```
cond_names = {'baby','book','bottle','cat','dog','hand','shoe','spoon'};
% Duplicate the MCP data because we will make some changes to the stimuli
MCP_data_object = MCP_data;

% Import the exact stimulus orders for each subject from an external table
% so that we can discriminate exemplars, which did not have unique trigger
% IDs (e.g., baby1 and baby2 are both trigger 1 'baby')
object_names = load('adult_stim_order.mat');

% Loop through the old trigger / mark IDs and replace them one at a time
for old_mark = 1:length(cond_names)
    old_name = cond_names{old_mark};
    fprintf('Replacing %s:\n',cond_names{old_mark});
    
    % Loop through the subjects and replace triggers one at a time
    for s_idx = 1:length(MCP_data_object)
        fprintf('Subj: %s... ', MCP_data_object(s_idx).Subject.Subject_ID);
        
        % This function is specific to our dataset (saved locally) and
        % screens out the relevant stimulus category from the list
        new_names = get_names_from_orders(MCP_data_object(s_idx),old_mark, object_names.orders(:,s_idx), cond_names);
        
        % The MCP_relabel_stimuli can take a specific condition (baby) or
        % trigger number (1) and replace it with a different label OR
        % replace each instance of that condition with a vector of specific
        % changes (vector must be same length as the number of instances).
        try
            MCP_data_object(s_idx) = MCP_relabel_stimuli(MCP_data_object(s_idx),old_mark,new_names,0);
            fprintf('OK!\n');
        catch
            onsets = MCP_data_object(s_idx).fNIRS_Data.Onsets_Matrix(:,old_mark);
            fprintf('Failed. Found %g onsets but %g replacements.\n',sum(onsets),length(new_names));
        end
    end
    
    % Removes the category-level condition that was just replaced by the
    % exemplars.
    MCP_data_object = MCP_delete_stimuli(MCP_data_object,old_mark,0);
end



```

Then you can run the nfold:

```

object_key = [{MCP_data_object(1).Experiment.Conditions.Name};...
    cellfun(@(x) x(1:(end-1)),{MCP_data_object(1).Experiment.Conditions.Name},'UniformOutput',false)]';

test_set = {'baby1', 'book1', 'bottle1', 'cat1', 'dog1', 'hand1', 'shoe1', 'spoon1'};

results = nfold_generalize_ParticipantLevel(...
        MCP_data_object,...
        'baseline_window',[-4,0],...                % Baseline window to average and subtract from the time window
        'time_window',[3,8],...                     % Time window to analyze (in sec)
        'summary_handle',@nanmean,...               % Which function to use to summarize data to features
        'test_handle',@mcpa_classify,...            % Which classifier to call (also can have opts_struct)
        'cond_key',object_key,...                   % This key specifies the relationships between exemplars and their categories
        'test_marks',test_set,...                   % List of specific exemplars to hold out for the test set (all others used in training)
        'verbose',false,...
        'opts_struct', opts);

```


