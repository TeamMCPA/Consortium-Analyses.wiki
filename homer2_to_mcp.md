homer2_to_mcp Grabs data from the struct in a Homer2-formatted .nirs file
and creates an MCP struct for multivariate pattern analyses

**NOTICE:** The funtion is for one .nirs file at a time only (i.e., one 
single subject, one single probe, one run. There is a superceding 
function that can call multiple files (for multiple probes and/or 
multiple runs) and stitch them together by looping over this function.

The MCP_struct contains the following fields:

**1. Subject:**
This field collects some information about the subject, and the
path of the nirs file. It contains two subfield:
  
  * "Subject_ID" (From the commandline)

  * "Directory" (From the nirsfile)

**2. Experiment:**
This field collects the data of "Runs", "Probe", and "Conditions".
Each of the subfield contains fields.

 * "Runs": Run_ID, (From the commandline)
          Index, (From the commandline)
          Source_files. (From the nirs file)
 * "Probe_arrays": Array_ID, (From the commandline)
                 Channels_in_Array, (From the nirsfile)
                 Geometry. (From the nirsfile, not collected right now)
 * "Conditions": Name, (From the commandline)
                Condition_mark. (From the nirsfile)

**3. fNIRS_Data:**
This field collects the data of "Sampling_frequency", "Onsets_Matrix", and "Hb_data".
"Hb_data" contains subfields.

  * "Sampling_frequency" Mean sampling frequency from the t vector
  * "Onsets_Matrix" (From the nirsfile)
  * "Hb_data": Oxygenated, (From the nirsfile)
             Deoxygenated, (From the nirsfile)
             Toal. (From the nirsfile)

The function is the process of how these fields obtain the data.

**Created by:**
Chengyu Deng & Benjamin Zinszer 7 june 2017