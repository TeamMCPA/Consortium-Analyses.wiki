Creates a struct that contains all data need to run follow up analyses plus the classification accuracies

**Input:**

* parse_input: input into the cross validation wrapper (output from parse_inputs)
* cv_function: cross validation wrapper (as a string, not function handle)
* all_sets: all feature subsets to explore
* num_subj: number of subjects
* num_feature: number of features to classify with
* num_cond: number of conditions to classify with
* current_dimensions: dimensions the data is in when leaving summarize_MCPA_struct
* final_dimensions: dimension the data should be in when leaving split_test_and_train
* pattern_data: summarized multivariate data
* event_types: all event types or conditions in this experiment

**Output:** struct containing all cross validation and classification parameters, plus empty fields to store accuracies in.