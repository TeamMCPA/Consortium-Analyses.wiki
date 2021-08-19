Wrapper function that takes in an MCP struct and all cross validation and classification parameters and converts data to a summarized MCPA struct ready for folding.

**Method**

1. takes in input to the cross validation wrapper, parses it, and validates all input is correct
2. creates a subset of features to search if the user specifies to run a feature subsetting search
3. if specified, scales data within each session
4. epochs the data within the specified time window
5. summarizes the data according to use specifications or recommend_dimensions if nothing specified.
6. creates a results struct ready for classification