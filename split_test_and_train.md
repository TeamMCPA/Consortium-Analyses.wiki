Splits summarized multivariate data into test and training sets and creates labels for both sets

**Input:**

* fold_idx: index of the held out subject, session, or trials (if k-fold)
* conditions: conditions used for classification
* pattern_data: summarized multivariate patterns
* event_types: all events or conditions in this experiment
* final_dimensions: dimensions the data should have when leaving this function
* dimension_labels: current dimensions the data is in (after leaving summarize_MCPA_struct)
* test_events: [] if not using nfold_generalize_ParticipantLevel, otherwise, this corresponds to which exemplars are in the test set
* train_events: [] if not using nfold_generalize_ParticipantLevel, otherwise, this corresponds to which exemplars are in the train set
* subject_labels: [] unless doing k-fold, otherwise, the k-fold wrapper initializes the subject labels outside of this function

**Returns:**

* training data
* training labels
* test data
* test labels

