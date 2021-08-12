Resample hemoglobin data as if the machine had a different sampling rate

This is useful when doing timeXfeatures classification, or if comparing
data with different sampling rates. 
All resampling is done within session.
Generates a new onsets, Oxy, Deoxy, and Total hemoglobin matrices.
Updates indices for time sampling and for which samples belong to which
session in the Runs field.

**Input:**

* mcp_file: can be the name of an MCP file or the MCP file itself
* new_sampling_rate: your desired sampling rate
* save_flag: save the new data locally

**Example**

```
% resample to 1 Hz, dont save results to working directory
MCP_data = MCP_resample_data(MCP_data,1,0);
```

**Created by:**
Benjamin Zinszer & Anna Herbolzheimer 3 Sept 2020
edited AH 26 May 2021 - added mask for dropped channels