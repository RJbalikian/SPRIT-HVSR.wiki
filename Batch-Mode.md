# Introduction
Batch mode is used to process multiple HVSR sites at once. Because it is working on multiple sites, if one site fails to process for some reason, it will continue to work on the other sites and stop processing the one that failed. The processing status of each site can be accessed using [Processing status] key or attribute of the resulting HVSRBatch object.

# Usage
Batch mode is used by using the `source='batch'` parameter either in the `sprit.run()` or `sprit.fetch_data()` function. If using sprit.run(), the datapath parameter should be set either to a filepath that can be read using pandas.read_csv() or directly to a pandas data frame.

# Batch file format
