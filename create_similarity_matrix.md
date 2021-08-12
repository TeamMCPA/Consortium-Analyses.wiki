abstract feature vectors into similarity space

inputs: 
* feature matrix (feature representations with dimensions:
        condition x feature x session x subject
* opts (your opts struct)

returns: 

* matrix containing the similarity structure for each session
         and each subject