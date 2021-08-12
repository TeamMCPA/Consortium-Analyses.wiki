Wrapper for KNN classification

Takes in training data, training labels, testing data, testing labels and
an opts struct with parameters for classification
outputs the classification results.


**Classification Options**

opts.pairwise: if true will make all possible pairwise contrasts between the classes. If false, it will test all n-way comparison of class labels for permutation of labels with highest correlation to the training set.

all other options are MATLAB's built in parameters, which can be found [here](https://www.mathworks.com/help//stats/fitcknn.html)

**How to Select MATLAB's Classification Options**

```
opts = struct;
opts.pairwise = true; % decoding toolbox options
opts.NumNeighbors = 5; % MATLAB's options - the field name must match MATLAB's naming conventions exactly
```


