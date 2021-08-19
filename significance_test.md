Test the decoding accuracy's significance using a permutation test.

Repeats the cross validation n_iter times, and on each iteration, randomly shuffle the group data's labels to produce a null distribution.

**Input:**

* MCP_struct: struct with multivariate data
* results_struct: results struct outputted from cross validation wrappers
* n_iter: number of permutations/iterations to use in the permutation test
* test_type: type of cross validation
* semantic_model: if using model based classification, this is the training model used, otherwise: []
* semantic_labels: if using model based classification, these are the training labels used, otherwise: []


**Returns:**

* p-value
* null distribution
