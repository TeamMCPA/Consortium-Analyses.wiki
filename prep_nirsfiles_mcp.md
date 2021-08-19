Prepares nirs files for preprocessing.

**Input:**
* nirs_files: string with path to the nirs files. Example: './**/*.nirs'
* delim_string: string used to delimitate naming conventions in the nirs file. Example: '_'
* subj_string: name of subject. Example 'dec'

**Returns:** a cell array with all nirs files to preprocess or build an mcp struct with.