This function serves as a wrapper for homer2_to_mcp. It’s built to handle multiple probes and multiple runs within each subject. For each probe and run, build_mcp will grab data from a Homer2-formatted .nirs file and create an MCP struct for multivariate pattern analysis. 

Inputs:
* Data_file_array: an r-by-p cells for r runs and p probes. Each cell should contain the path to a Homer2-formatted .nirs file
* Subject_id: a cell array of length N containing the names of each subject
* Probe_array_id: a cell array of length N containing the name of the probe layout
* Marks_matrix_name: name of the field containing trial onset marks. Should be a string.

The output of this file is a complete MCP struct with the following fields for each subject:
1. Subject:
This field collects some information about the subject, and the
path of the nirs file. It contains two subfield:
  "Subject_ID" (From the commandline)
  "Directory" (From the nirsfile)

2. Experiment:
This field collects the data of "Runs", "Probe", and "Conditions".
Each of the subfield contains fields.
  "Runs": Run_ID, (From the commandline)
          Index, (From the commandline)
          Source_files. (From the nirs file)
  "Probe_arrays": Array_ID, (From the commandline)
                 Channels_in_Array, (From the nirsfile)
                 Geometry. (From the nirsfile, not collected right now)
  "Conditions": Name, (From the commandline)
                Condition_mark. (From the nirsfile)
3. fNIRS_Data:
This field collects the data of "Sampling_frequency", "Onsets_Matrix", and "Hb_data".
"Hb_data" contains subfields.
  "Sampling_frequency" Mean sampling frequency from the t vector
  "Onsets_Matrix" (From the nirsfile)
 "Hb_data": Oxygenated, (From the nirsfile)
             Deoxygenated, (From the nirsfile)
             Toal. (From the nirsfile)



Examples:

```
MCP_data = build_MCP(...
    nirs_files,...                                      % the filenames
    subjects,...                                        % subject IDs
    repmat({'shimadzu139'},length(subjects),1),...      % probe IDs
    's');                                               % field for stims
```



