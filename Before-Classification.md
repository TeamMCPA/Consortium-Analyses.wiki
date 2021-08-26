Before running a classifier, NIRS data must be preprocessed and organized into an MCP struct. This can be done using the function [build_MCP](https://github.com/TeamMCPA/Consortium-Analyses/wiki/build_MCP)

MCP structs contain the following fields:

* Subject: This field collects some information about the subject, and the path of the nirs file. It contains two subfields: 
  * "Subject_ID" (From the commandline) 
  * "Directory" (From the nirsfile)
* Experiment: This field collects the data of "Runs", "Probe", and "Conditions". Each of the subfield contains fields. 
  * "Runs": Run_ID, (From the commandline) Index, (From the commandline) Source_files. (From the nirs file) 
  * "Probe_arrays": Array_ID, (From the commandline) Channels_in_Array, (From the nirsfile) Geometry. (From the nirsfile, not collected right now) 
  * "Conditions": Name, (From the commandline) Condition_mark. (From the nirsfile)
* fNIRS_Data: This field collects the data of "Sampling_frequency", "Onsets_Matrix", and "Hb_data". 
  * "Hb_data" contains subfields. 
  * "Sampling_frequency" Mean sampling frequency from the t vector 
  * "Onsets_Matrix" (From the nirsfile) 
  * "Hb_data": Oxygenated, (From the nirsfile) Deoxygenated, (From the nirsfile) Total. (From the nirsfile)

Once data is in this format, no additional changes need to happen. However, there are times where the user might want to make changes to the organization of this file. 

For example, the default condition names in the MCP file are the integer condition marks from the nirsfile (e.g. 1, 2, etc.). If the user wishes to change these condition marks to condition names, they can use the function MCP_relabel_stimuli.

```
cond_names = {'baby','book','bottle','cat','dog','hand','shoe','spoon'};
for old_mark = 1:length(cond_names)
    MCP_data = MCP_relabel_stimuli(MCP_data,old_mark,cond_names{old_mark},0);
end
```

After running the above example, condition names will be changed from {1,2,3,4,5,6,7,8} to {'baby','book','bottle','cat','dog','hand','shoe','spoon'}.

After running this relabelling, it can be helpful to delete the old names from the condition field. To do this, the user can run MCP_delete_stimuli.

```
for old_mark = 1:length(cond_names)
    % Removes the category-level condition that was just replaced by the
    % exemplars.
    MCP_data_object = MCP_delete_stimuli(MCP_data_object,old_mark,0);
end
```

Finally, another thing the user might want to change is the sampling rate. To do so, they can run MCP_resample_data.

```
% Let's say the sampling rate is 8.13 Hz, and we'd like to downsample to 1 Hz:
MCP_data = MCP_resample_data(MCP_data,1,0);
```


**Functions:**

_Preprocessing:_
* [preproc_hmr](https://github.com/TeamMCPA/Consortium-Analyses/wiki/preproc_hmr)
* [build_MCP](https://github.com/TeamMCPA/Consortium-Analyses/wiki/build_MCP)
* [Homer2_to_mcp](https://github.com/TeamMCPA/Consortium-Analyses/wiki/homer2_to_mcp)


_Organizing the MCP data:_
* [MCP_delete_stimuli](https://github.com/TeamMCPA/Consortium-Analyses/wiki/MCP_delete_stimuli)
* [MCP_relabel_stimuli](https://github.com/TeamMCPA/Consortium-Analyses/wiki/MCP_relabel_stimuli)
* [MCP_resample_data](https://github.com/TeamMCPA/Consortium-Analyses/wiki/MCP_resample_data)
