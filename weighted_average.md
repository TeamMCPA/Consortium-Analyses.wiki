compute the weighted average for (dis)similarity matrices

used in rsa_classify

**Input**

* similarity_matrices: (dis)similarity matrices for either the testor traing data (condition x condition x session x subject)
* training_mat: true/false flag for if this is the training data
* opts: classification options struct

**Output**

* averaged data in format: condition x condition x session x subject