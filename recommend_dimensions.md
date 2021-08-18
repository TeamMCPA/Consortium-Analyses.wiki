this function recommends dimensions for different methods of classification

**Input:**
* results_struct - input into our cross validation function. We use this to determine what kind of classification the user wants
* isWithinSubjects - marks whether the user is doing within subjects cross validation. This would call for different recommended dimension than between subjects cross validation

**Output:** a list of the recommended dimensions to summarize over


**Default Summarization Options**

_RSA_

* leave one session out, within subjects:
> * summarize_dimensions = {'repetition', 'time'}; 
> * final_dimensions = {'condition', 'feature', 'session'};
* k-fold, within subjects:
> * summarize_dimensions = {'time', 'repetitionXsession', 'conditionXrepetition+session'};         
> * final_dimensions = {'condition+repetition+session', 'feature'};
* between subjects:
> * summarize_dimensions = {'repetition', 'time'}
> * final_dimensions = {'condition', 'feature', 'session', 'subject'}

_MCPA_

* leave one session out, within subjects:
> * summarize_dimensions = {'repetition', 'time'}
> * final_dimensions = {'conditionXsession', 'feature'}
* k-fold, within subjects:
> * summarize_dimensions = {'time', 'repetitionXsession', 'conditionXrepetition+session'}
> * final_dimensions = {'condition+repetition+session', 'feature'}
* between subjects:
> * summarize_dimensions = {'repetitionXsession', 'repetition+session', 'time'}
> * final_dimensions = {'conditionXsubject', 'feature'}

_ALL Others_

* within subjects:
> * summarize_dimensions = {'time'}
> * final_dimensions = {'conditionXrepetitionXsession', 'feature'}
* between subjects:
> * summarize_dimensions = {'repetitionXsession', 'time'}
> * final_dimensions = {'conditionXrepetition+sessionXsubject', 'feature'}





**Created by:** Anna Herbolzheimer and Ben Zinszer 2019
* updated AH summer 2020