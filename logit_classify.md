**Logistic Regression Wrapper**

Takes in training data, training labels, testing data, testing labels and
an opts struct with parameters for classification
outputs the classification results


**Classification Options**

opts.pairwise: if true will make all possible pairwise contrasts between the classes. If false, it will test all n-way comparison of class labels for permutation of labels with highest correlation to the training set.

all other options are MATLAB's built in parameters, which can be found [here](https://www.mathworks.com/help/stats/fitcecoc.html#d123e296974) and [here](https://www.mathworks.com/help/stats/templatelinear.html#bu216oi-2)

