abstract feature vectors into dissimilarity space

inputs: 
* feature matrix (feature representations with dimensions:
        condition x feature x session x subject
* opts (your opts struct)

returns: 

* matrix containing the dissimilarity structure for each session
         and each subject