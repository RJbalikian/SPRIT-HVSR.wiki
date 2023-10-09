# Introduction
Often HVSR campaigns involve several sites or individual measurements. If data quality is high, many or most of these can be processed with minimal input. For this reason, batch processing is a key feature of the sprit package.

The easiest and best way to implement batch processing is to create a csv (or similar file) that can be read by [pandas.read_csv()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html). Each row in this file is a different site/measurement location, and each column represents a keyword argument passed to `sprit.run()`

Batch mode is used to process multiple HVSR sites at once. Because it is working on multiple sites, if one site fails to process for some reason, it will continue to work on the other sites and stop processing the one that failed. The processing status of each site can be accessed using [Processing status] key or attribute of the resulting HVSRBatch object.

# Usage
Batch mode is used by using the `source='batch'` parameter either in the `sprit.run()` or `sprit.fetch_data()` function. If using sprit.run(), the datapath parameter should be set either to a filepath that can be read using pandas.read_csv() or directly to a pandas data frame.

# Batch file format
