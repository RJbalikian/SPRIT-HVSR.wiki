# How to access sample data

Select sample data is provided with the `sprit` package to aid in learning the tools and functionalities of the package. Sample data can be accessed directly as specific files, or through the batch function.

## Single sample files
```python
hvsr_data = sprit.run(datapath='sample1') # datapath='sample' will default to this file
hvsr_data = sprit.run(datapath='sample2', source='file') # source='file' may be set explicitly but 'file' is also the default value of source
hvsr_data = sprit.run(datapath='sample3') #There are currently 6 sample files provided
hvsr_data = sprit.run(datapath='sample4') 
hvsr_data = sprit.run(datapath='sample5') 
hvsr_data = sprit.run(datapath='sample6') 
```
In each of these cases, the hvsr_data variable will be an instance of the [HVSRData class](https://rjbalikian.github.io/SPRIT-HVSR/sprit_hvsr.html#sprit.sprit_hvsr.HVSRData).

## Batch sample files
Data may also be processed in batch mode, with multiple files being read in at once.

```python
batch_data = sprit.run(datapath='sample', source='batch') #source='batch' must be specified explicitly for batch mode.
```
In this case, batch_data is an instance of the [HVSRBatch class](https://rjbalikian.github.io/SPRIT-HVSR/sprit_hvsr.html#sprit.sprit_hvsr.HVSRBatch). The HVSRBatch class is essentially a collection of individual HVSRData objects. All the main sprit functions are intended to work on HVSRBatch and/or HVSRData objects.

Batch mode is most easily used by creating a csv file with rows for individual data and columns with the column name specifying the parameter name that will be read into sprit.run() and the column value indicating the value of that parameter for that row/site.

In batch mode, if you would like to see the csv table, set `verbose=True`:
```python
batch_data = sprit.run(datapath='sample', source='batch', verbose=True) #source='batch' must be specified explicitly for batch mode.
```

Here is a sample csv file/table. When not using sample data, the _datapath_ parameter should be set either to a filepath for a file that can be read using pandas.read_csv() or directly to a pandas.DataFrame().

| datapath | site | source | acq_date | starttime | endtime | tzone | xcoord | ycoord | elevation | input_crs |
|----------|------|--------|----------|-----------|---------|-------|--------|--------|-----------|-----------|
| /home/fpath/... | SampleHVSRSite1 | file | 2/15/2023 | 17:04 | 17:34 | UTC        | -87.529  | 41.691 | 582.2 | EPSG:4326 |
| /home/fpath/... | SampleHVSRSite2 | file | 2/15/2023 | 15:32 | 16:00 | US/Central | -87.5376 | 41.669 | 584.9 | EPSG:4326 |
| /home/fpath/... | SampleHVSRSite3 | file | 7/18/2023 | 14:32 | 14:55 | UTC        |          |        |       |           |
| /home/fpath/... | SampleHVSRSite4 | file | 7/18/2023 | 16:09 | 16:29 | UTC        |          |        |       |           | 
| /home/fpath/... | SampleHVSRSite5 | file | 7/18/2023 | 16:39 | 17:00 | US/Eastern |           |        |       |           |
| /home/fpath/... | SampleHVSRSite6 | file | 7/11/2023 | 15:10 | 15:28 | UTC        |           |        |       |           |

Note that not every cell is filled. In this case, sprit will use the default value for that parameter.