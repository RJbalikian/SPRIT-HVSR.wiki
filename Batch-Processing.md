# Introduction
Often HVSR campaigns involve several sites or individual measurements. If data quality is high, many or most of these can be processed with minimal input. For this reason, batch processing is a key feature of the sprit package.

The easiest and best way to implement batch processing is to create a csv (or similar file) that can be read by [pandas.read_csv()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html). Each row in this file is a different site/measurement location, and each column represents a keyword argument passed to `sprit.run()`

Batch mode is used to process multiple HVSR sites at once. Because it is working on multiple sites, if one site fails to process for some reason, it will continue to work on the other sites and stop processing the one that failed. The processing status of each site can be accessed using [Processing status] key or attribute of the resulting HVSRBatch object.

# Usage
Batch mode is used by using the `source='batch'` parameter either in the `sprit.run()` or `sprit.fetch_data()` function. If using sprit.run(), the datapath parameter should be set either to a filepath that can be read using pandas.read_csv() or directly to a pandas data frame.

# Batch file format
**NOTE**: The sample data represents real, HVSR data, but the locations have been changed

| datapath | site | source | acq_date | starttime | endtime | tzone | xcoord | ycoord | elevation | input_crs |
|----------|------|--------|----------|-----------|---------|-------|--------|--------|-----------|-----------|
| /home/fpath/... | SampleHVSRSite1 | file | 2/15/2023 | 17:04 | 17:34 | UTC        | -87.529  | 41.691 | 582   | EPSG:4326 |
| /home/fpath/... | SampleHVSRSite2 | file | 2/15/2023 | 15:32 | 16:00 | US/Central | -87.5376 | 41.6690| 584.9 | EPSG:4326 |
| /home/fpath/... | SampleHVSRSite3 | file | 7/18/2023 | 14:32 | 14:55 | UTC        | 456358   | 4610561| 587   | EPSG:32616|
| /home/fpath/... | SampleHVSRSite4 | file | 7/18/2023 | 16:09 | 16:29 | UTC        | 456900   | 4611055| 588   | EPSG:32616| 
| /home/fpath/... | SampleHVSRSite5 | file | 7/18/2023 | 16:39 | 17:00 | US/Eastern | 457908   | 4611959| 587   | EPSG:32616|
| /home/fpath/... | SampleHVSRSite6 | file | 7/11/2023 | 15:10 | 15:28 | UTC        | 452658   | 4610214| 754   | EPSG:32616|
