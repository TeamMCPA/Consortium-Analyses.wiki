MCP_DELETE_STIMULI removes stimuli in an MCP struct matching a name or
trigger number.

This is useful after the default naming, where integer marks get turned
into names (e.g., 3 -> 'm3'). The function can be applied to rename
multiple conditions at once (e.g., 'm2' and 'm3' -> 'cats')


**Input**

* mcp_file: may be either a Matlab file (*.mcp extension) or an MCP struct
in the current workspace.
* old_label_name: label to delete, can be integer or string
* save_flag: write data out. will have '_r' at the end of the original files name.

** Returns**
a new mcp file

**Created By:**
Chengyu Deng & Benjamin Zinszer 7 june 2017
revised bdz 19 oct 2018