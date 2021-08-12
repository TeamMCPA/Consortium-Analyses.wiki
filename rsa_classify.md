rsa_classify implements a correlation-based, (dis)similarity-space classifier
following Zinszer, Bayet, Emberson, Raizada, & Aslin's (2018, Neurophotonics)
method for all-possible-pairwise-comparisons and Zinszer, Anderson, Kang,
Wheatley, & Raizada's (2016, JoCN) approach for n-way comparison


**Input:**

opts: a struct that contains options for the classifier.
model_data:
model_labels:
test_data:
test_labels:

**Classification Options**

Inside of the opts struct, the following parameters can be set:

opts.comparison_type determines how the features will be abstracted:
   * if 'correlation', will use correlation-based similarity
   space (larger values more similar). opts.metric can be set to 
   'spearman', 'pearson', or 'kendall'.
   * if 'distance', will use pdist-based dissimilarity matrix
   (larger values are less similar). Any of the distance metrics from the
   pdist function (e.g., 'cosine', 'euclidean', 'seuclidean') can be set
   for the opts.metric value.
   Default setting is opts.similiarty_space=true, opts.metric='spearman'

   If similarity space is used, values are adjusted with Fisher's r-to-z
   transform (the hyperbolic arctangent of the correlation coefficient).

Only opts.exclusive=true mode is currently available.

opts.pairwise if true will make all possible pairwise contrasts between
the classes. If false, it will test all n-way comparison of class labels
for permutation of labels with highest correlation to the training set.

If opts.tiebreak is set to true (default), the correlation coefficients
are randomly adjusted by <1% of the smallest observed difference to
prevent exact matches and thus prevent ties in the classification. If
opts.tiebreak is set to false, the classifier will prefer classes
appearing earlier in the training set.

If opts.verbose is set to true (default is false), Fisher-adjusted
(hyperbolic arctangent) correlation matrices are displayed for all
subjects, sessions, etc.

default parameters can be found in [validate_classification_options_input](https://github.com/TeamMCPA/Consortium-Analyses/wiki/validate_classification_options_input)

**Method**

For test and training data separately, data is first abstracted into (dis)similarity space inside of each session, resulting in a CxC (dis)similarity matrix for each subject and each session (C = # conditions). Then, (dis)similarity matrices are averaged within subjects, then across subjects. If using similarity space, data is then standardized using the hyperbolic arctangent. 

**Handling Missing Data**

Pdist based functions cannot handle missing data. Therefore, when creating (dis)similarity matrices, missing columns are deleted from the average response vectors. 

**Dependent on the following functions:**

* [create_similarity_matrix](https://github.com/TeamMCPA/Consortium-Analyses/wiki/create_similarity_matrix)
* [create_dissimilarity_matrix](https://github.com/TeamMCPA/Consortium-Analyses/wiki/create_dissimilarity_matrix)
* [pairwise_rsa_test](https://github.com/TeamMCPA/Consortium-Analyses/wiki/pairwise_rsa_test)

