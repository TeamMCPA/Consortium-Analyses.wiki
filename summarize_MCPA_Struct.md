summarize_MCPA_Struct converts an MCPA struct of windowed data to
multivariate patterns using any summarizing function, such as nanmean.

**Input:**
* summary_function: a function handle or cell array containing function
handles to be evaluated
MCPA_struct: the multivariate pattern data to summarize
* summarize_dimensions: char or cell array containing chars to indicate
on which dimensions the summary_function should be applied.
* summarize_dimensions: order and method in which dimensions should be summarized


**Examples:**

Multiple dimensions can be concatenated before applying summary function
by using the X operator, as in example below:

This version will average (using nanmean) over all repetitions within a
session, and then average again (using nanmean) over all sessions.

```
summarize_MCPA_Struct(@nanmean, MCPA_struct, {'repetition','session'})
```

This version will concatenate all repetitions across sessions into a
single set and take the average (nanmean). 

```
summarize_MCPA_Struct(@nanmean, MCPA_struct, {'repetitionXsession'})
```

If the number of repetitions is equal in each session, there is no 
difference between these two uses, but if some sessions have more 
repetitions than others, these two cases weight the individual 
repetitions differently in the grand average.


To concatenate two dimensions, and then average over that concatenated dimension, run:

```
summarize_MCPA_Struct(@nanmean, MCPA_struct, {'repetitionXsession', 'repetition+session'})
```

Including 'X' in the string indicates that dimensions should be concatenated. Including '+' in the string indicates that previously concatenated dimensions should be averaged.