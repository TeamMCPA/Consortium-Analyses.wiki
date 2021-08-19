If parameters are left unspecified, validate_classification_options_input will populate a classification options struct with default values.

**Defaults for Each Classifier**

_mcpa_classify_

* opts.metric = 'spearman'
* opts.comparison_type = 'correlation'
* opts.tiebreak = true
* opts.exclusive = true
* opts.pairwise = false

_rsa_classify_

* opts.metric = 'spearman'
* opts.comparison_type = 'correlation'
* opts.tiebreak = true
* opts.exclusive = true
* opts.pairwise = false
* opts.weighted_average = false;
* opts.verbose = false; 


_libsvm_classify_
* opts.libsvm_options = '-s 0 -t 0 -q';

_all other classifiers_
* opts.pairwise = false;

knn_classify uses MATLAB's default values [here](https://www.mathworks.com/help//stats/fitcknn.html) unless otherwise specified.

svm_classify uses MATLAB's default values [here](https://www.mathworks.com/help/stats/fitcsvm.html) unless otherwise specified.

logit_classify uses MATLAB's default values [here](https://www.mathworks.com/help/stats/fitcecoc.html) unless otherwise specified.






