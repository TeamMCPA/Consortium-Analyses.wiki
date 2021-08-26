This toolbox offers a wide range of cross validation options:

* [nfold_classify_ParticipantLevel](https://github.com/TeamMCPA/Consortium-Analyses/wiki/nfold_classify_ParticipantLevel): performs a between subjects comparison, where on each fold, one participant's data is held out as test data and the remaining participants' data are used as training data.
* [nfold_classify_WithinSubjects](https://github.com/TeamMCPA/Consortium-Analyses/wiki/nfold_classify_WithinSubjects): performs a within subjects comparison. The user can decide whether to use a k-fold cross validation or use a leave-one-session out cross validation (default).
* [nfold_generalize_ParticipantLevel](https://github.com/TeamMCPA/Consortium-Analyses/wiki/nfold_generalize_ParticipantLevel): performs a between subjects comparison, which tests for the generalization of a superordinate category.
* [model_based_classify_ParticipantLevel](https://github.com/TeamMCPA/Consortium-Analyses/wiki/model_based_classify_ParticipantLevel): only intended to be used with RSA classification. Each individual participant's data is compared to a semantic model. 
* [model_based_classify_SessionLevel](https://github.com/TeamMCPA/Consortium-Analyses/wiki/model_based_classify_SessionLevel): only intended to be used with RSA classification. Each individual session's data is compared to a semantic model. 


The only input required for nfold_classify_* functions is an MCP struct, however many parameters in these functions can be changed.
The input required for model_based_classify_* functions is an MCP struct, a model to compare the nirs data to, and the labels of that model.

Default cross validation parameters can be found [here](https://github.com/TeamMCPA/Consortium-Analyses/wiki/parse_inputs)
Default classification parameters can be found [here](https://github.com/TeamMCPA/Consortium-Analyses/wiki/validate_classification_options_input)