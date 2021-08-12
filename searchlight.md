Searchlight function for selecting the N closest channels to seed
channel(s)

**Inputs:**
* MCP_data: multivariate pattern data  (data, with correct src and detector
coordinates)
seed: vector channel number(s) corresponding to the desired center points 
from which to compute the searchlight. If empty > all channels
* N: number of total channels to return (N-1 channels plus the seed)
outputs: 
* chan_list: length(seed) x N  matrix storing the N-1 closest channels 
surrounding each seed plus the seed 

**Created by:**
Alexis Black, Claire Kabdebon, Alice Wang -- November 2020