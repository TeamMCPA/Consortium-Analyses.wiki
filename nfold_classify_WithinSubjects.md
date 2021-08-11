function to classify sessions from individual participants

n-fold within subjects cross-validation for n subjects with m sessions
to classify individual sessions' average response patterns.


This wrapper allows the user to choose if
features will be averaged within-participants to produce a single
participant-level observation or if individual events will be preserved.
If the featuers are averaged within-participants, the training set
is constrained to the number of participants minus 1. Otherwise the
training set will be (participants - 1) * (number of instances of an
object).
