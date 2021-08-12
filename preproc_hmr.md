preproc_hmr  Use Homer2 functions to preprocess .nirs data file according
to standard Princeton Baby Lab pipeline

  NEW_FILENAME = PREPROC_HMR( FILENAME, PARAMS_FILE ) applies the 
  parameters defined in PARAMS_FILE to the .nirs file specified in 
  FILENAME. Name of the new file is returned as a string.

  The following preprocessing procedures are performed (in order):
  1. Convert intensity (d) to optical density (dod)
  2. Detect motion artifacts in dod and apply spline correction
  3. Apply wavelet correction to dod for motion artifacts
  4. Bandpass filter dod data
  5. Convert optical density (dod) to concentrations (dc)
  6. Remove bad channels based on max/min values for dc
  7. Perform block averaging on all channels (except bad channels)


** Created by: **
Benjamin Zinszer 05 oct 2018
