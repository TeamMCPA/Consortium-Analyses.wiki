nfold_generalize_ParticipantLevel takes an MCP struct and performs
n-fold cross-validation for n subjects to classify individual
participants' average response patterns to NOVEL stimuli. Training data
are obtained from n-1 leftout participants and using *only the non-test*
marker types for a given category. Test set data are the
non-intersecting set of marker types in the left-out participant. This
test is for generalization of a superordinate category.

Example: Category A (m1, m2) vs. Category B (m3, m4)
Training set will be CatA(m1) vs. CatB(m3) from n-1 participants
Test set will be CatA(m2) vs. CatB(m4) from the nth participant
After each such n-fold procedure, the marker types can be re-shuffled
between training and test sets.

Like nfold_classify_ParticipantLevel, this wrapper also assumes that
features will be averaged within-participants to produce a single
participant-level observation. Thus the training set is constrained to
the number of participants minus 1. Several parameters can be changed,
including which functions are used to generate features and what
classifier is trained.