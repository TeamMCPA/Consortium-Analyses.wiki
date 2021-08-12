for model based classification

check that the model matrix is in fact already in representational (dis)similarity space
if not, abstract it into representational (dis)similarity space using the
same metrics as for the held out subject's data

**Input**

* semantic_model: model used in comparison
* semantic_model_labels: labels for model used in comparison
* conditions: all conditions in this sample (not just those used in classification)
* input_struct: input into cross validation wrapper that was parsed out in parse_inputs

**Output**
a semantic model in (dis)similarity space and the models labels