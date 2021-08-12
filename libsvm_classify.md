libsvm_classify uses the LIBSVM library to use support vector machines for classification. The benefit to libsvm_classify over svm_classify is that it does not require MATLAB's Machine Learning Toolbox, and it is faster than MATLAB's implementation. 

The LIBSVM library can be downloaded [here](https://www.csie.ntu.edu.tw/~cjlin/libsvm/)


**Handling Missing Data**

LIBSVM does not have default methods for handling missing data. Therefore, rows and columns with missing values will be deleted before classification. 



