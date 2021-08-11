Co-register channels to a region of interest

**Inputs:**

* n_chan: number of channels on nirs cap, not number included in analysis
* n_areas: number of Brodmann's areas - eventually we could update this so
that we can also use other regions of interest, but for now this parameter
should always be 47
* brain_atlas: file path to find an atlas for comparing channel locations to
* channel_locs: POS file that contains where the probes sat for a single
participant's session
* use_proportional: true/false on whether to use proportional channel assignment

**Output** 

a matrix of size: C x B where C = number of channels and F = number of features (brain regions). If co-registering to the one nearest ROI, the matrix elements will be 0’s or 1’s, with 1’s indicating which ROI the channel was assigned to. If co-registering portionally to ROI’s, elements will indicate what percent of the percent of channels are located in each ROI. 
