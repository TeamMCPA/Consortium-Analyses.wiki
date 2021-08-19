Returns a matrix that contains HbO data for target 
subject in each type, feature, time, and type repetition.

First we construct the index matrix that contains specific index of event
onsets in the hemoglobin data. Then use the index matrix to find 
corresponding windows of hemoglobin data and copy them to the output.

**Input:**
* mcp_struct: multivariate patterns
* features: features included in this analysis
* channels: channels included in this analysis
* time_window: window in which to average hemoglobin
* event_types: all event types or conditions in this experiment
* base_window: window to baseline correct data with
* hemoglobin: type of hemoglobin to use in analysis ('Oxy', 'Deoxy', 'Total', 'Oxy+Deoxy', etc.)
* session_index: session to extract events from

**Output:**
event_matrix: time x feature x rep x condition


**Created by:**
Chengyu Deng & Benjamin Zinszer 5 may 2017

revised bdz 29 aug 2019

revised ah 2019-2020