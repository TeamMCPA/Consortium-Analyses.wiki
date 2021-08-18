create a cell array that will flexibly subset out one dimension out of a multidimensional matrix

**Input:**
* current_dimensions: list of the dimensions your matrix currently has (e.g. {'time', 'condition', 'feature'})
* dim_to_match: dimension you want to subset out (e.g. 'time')
* value_to_inset: what indices of that dimension do you want to subset (e.g. 1:5)