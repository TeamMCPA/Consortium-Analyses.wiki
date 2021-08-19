Function to simulate NIRS data. Useful for sanity checking new classifiers.

**Input:**

* channel_category_means - a vector containing the mean value for each
* channel, e.g. [10, 30] or [10, 10]
* channel_category_sds - a vector containing the standard deviation for
* each channel 
* time_sds - a vector containing the standard deviation over time for each category 
* num_chans - number of channels
* num_trials - number of trials for each category - if classes are
* balanced, input 1 value. Otherwise enter a vector of how many trials
* exist for each category
* num_categories - number of categories

**Returns:**

Simulated data and it's labels