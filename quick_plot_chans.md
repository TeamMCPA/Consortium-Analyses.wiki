simple plotter for probe layouts in MCP data

Input one (singleton) MCP struct (e.g., one subject), and click on any
detector in the figure to view the Oxy fNIRS data for the channels
associated with that detector. Set show_grid to 0 to prevent channel
lines from being drawn. Lines will appear for each detector you click
instead.


**Input:**

* MCP_data: MCP_data_structure
* show_grid: set to 0 if you don't want lines drawn connecting channels, 1 otherwise


**Examples**

This function is called by the user outside of cross validation wrappers. It is useful for visualizing the cap and ensuring all probes are in their proper placement. 

```
load('MCP_data_structure.mcp') % enter the name of your MCP data struct as stored in your working directory here
quick_plot_chans(MCP_data, 0)
```

