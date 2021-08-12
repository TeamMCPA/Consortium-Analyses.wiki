mcpa_classify implements a correlation-based, channel-space classifier
following Emberson, Zinszer, Raizada & Aslin's (2017, PLoS One) method
and extending this approach to multiple conditions (>2). The MCPA
approach treats channels as features and compares the correlation
coefficients between classes in the training data (averaged across all
examples) and instances in the test data.

**Classification Options**

* Correlation statistic (pearson, spearman, or kendall) may be selected
using opts.metric, e.g., opts.metric='pearson'. If using a correlation metric with a distance based comparison, you can set opts.metric to '1-spearman' or '1-pearson'. 
* The comparison type ('distance' or 'correlation') can be set with the parameter opts.comparison_type.
* In 'non-exclusive' mode (the default), classification decisions are based
simply on the greatest Fisher-adjusted correlation between test instance
and classes in training set.
In 'exclusive' mode (opts.exclusive=true), the pairwise matches between
test classes are training classes are optimized for greatest sum of
Fisher-adjusted correlations.
* If opts.tiebreak is set to true (default), the correlation coefficients
are adjusted by <1% of the smallest observed difference to prevent exact
matches and thus prevent ties in the classification. If opts.tiebreak is
set to false, the classifier will prefer classes appearing earlier in the
training set.


default parameters can be found in [validate_classification_options_input](https://github.com/TeamMCPA/Consortium-Analyses/wiki/validate_classification_options_input)


**Handling Missing Data**

pdist functions are not built to handle missing data. If there are missing values in the comparison matrix, that row of features will be deleted. 



