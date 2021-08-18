validate that classes are balanced across each fold for kfold cross validation

**Input:**

* fold_start_idx_array - starting indices of each fold
* fold_end_idx_array - ending indices of each fold
* results_struct - results struct from input parser
* num_folds - number of CV folds
* subject_labels - array for the labels of each trial

**Output** a matrix where each row represents which indices of the participants' data will be held out in each fold. Data classes will be balanced across the folds. 

**Created by:** Anna Herbolzheimer summer 2020