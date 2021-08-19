This toolbox supports the following classification methods:

* [pairwise_rsa_test](https://github.com/TeamMCPA/Consortium-Analyses/wiki/pairwise_rsa_test)
* [rsa_classify](https://github.com/TeamMCPA/Consortium-Analyses/wiki/rsa_classify)
* [mcpa_classify](https://github.com/TeamMCPA/Consortium-Analyses/wiki/mcpa_classify)
* [knn_classify](https://github.com/TeamMCPA/Consortium-Analyses/wiki/knn_classify)
* [logit_classify](https://github.com/TeamMCPA/Consortium-Analyses/wiki/logit_classify)
* [svm_classify](https://github.com/TeamMCPA/Consortium-Analyses/wiki/svm_classify)
* [libsvm_classify](https://github.com/TeamMCPA/Consortium-Analyses/wiki/libsvm_classify)


The classification method can be selected by setting the 'test_handle' parameter when running a cross validation wrapper as follows:

```

% run RSA using a between subjects cross validation
results = nfold_classify_ParticipantLevel(...
        MCP_data,...
        'test_handle',@rsa_classify...             % Which classifier to call (also can have opts_struct)
        );


% run SVM using a between subjects cross validation
results = nfold_classify_ParticipantLevel(...
        MCP_data,...
        'test_handle',@svm_classify...             % Which classifier to call (also can have opts_struct)
        );

```

Each classifier has a set of default parameters, which can be found [here](https://github.com/TeamMCPA/Consortium-Analyses/wiki/validate_classification_options_input). Changing these parameters is done manually, by initializing an options struct. 

```

% first initialize the struct, and then reset one of the parameters
opts = struct;
opts.pairwise = true; % setting pairwise to true changes the default from false, but leaves all other default settings the same

% then run the cross validation
results = nfold_classify_ParticipantLevel(...
        MCP_data,...
        'test_handle',@svm_classify...             % Which classifier to call (also can have opts_struct)
        'opts_struct', opts);                      % if changing a classification parameter, be sure to pass in opts when calling the cross validation wrapper.

```
