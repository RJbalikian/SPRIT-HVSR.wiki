# Outline
The following basic steps are used when processing HVSR Data using SPRIT HVSR:
* Input parameters (including filenames)
* Read Metadata and Data
* Generate Probabilistic Power Spectral Densities
* Remove Noise (if needed) and handle gaps
* Generate and Calculate H/V ratios
* Find peaks in H/V Curve(s)
* Analyze and export

# Input parameters
The very first step of data processing using SPRIT is to input the parameters of interest. The code snippet below shows the input_params() function and its default values.
## sprit.input_params()
```python
hvsr_inputs = sprit.input_params(dataPath, #Datapath is the filepath(s) to the data
    site='HVSR Site', #This is a string for your site name, for your reference
    network='AM', #Network name, using the International Federation of Digital Seismograph Networks (FDSN) naming standards
    station='RAC84', #Station name, using the International Federation of Digital Seismograph Networks (FDSN) naming standards
    loc='00', #Location, using the FDSN naming standards
    channels=['EHZ', 'EHN', 'EHE'], #channel names, using the FDSN naming standards
    acq_date=str(datetime.datetime.now().date()), #Date of acquisition
    starttime = '00:00:00.00', #Start time of site data, especially important for Raspberry Shake or other long streams
    endtime = '23:59:59.999', #Start time of site data, especially important for Raspberry Shake or other long streams
    tzone = 'UTC', #Timezone of starttime and endtime
    dst = True, #Whether time is daylight savings DEPECRATED
    lon = -88.2290526, #Longitude (or xcoord) of seismometer at site
    lat =  40.1012122, #Latitude (or ycoord) of seismometer at site
    elevation = 755, #Elevation (or zcoord) of seismometer at site
    depth = 0, #Depth of seismometer at site
    instrument = 'Raspberry Shake', #Instrument being used
    metaPath = '', #Path to metadata (Poles and Zeros needed for PPSD step)
    hvsr_band = [0.4, 40] #Frequency band within which to analyze data
    )
```

# Read Metadata and Data
In some cases, the metadata (specifically, the Poles and Zeros information that is needed for the PPSD processing) is not contained in the main data file. This is true for any mseed file, for example. In this case, the needed data may be contained in a separate file in, for example, a StationXML format. If this is the case, the get_metadata() function will need to be run or the rest of the processing will not work.

The Poles and Zeros data for Raspberry Shake v7 data is included as a resource for the SPRIT package, and will be read in by default if Raspberry Shake is selected as an instrument and no metadata path is specified.
## sprit.get_metadata()
```python
# This will return a dictionary that is a copy of the input dictionary, plus an additional 'inv' key (for inventory) with the metadata
hvsr_params = sprit.get_metadata(
    params, #This is the dictionary output from the input_params() function. 
    write_path='' #Path to write inventory file with updated information from input_params(), if desired (not required)
    )
```

## sprit.fetch_data()
Based on the data in the input dictionary, this function will read in the actual data, and structure the data appropriately.

SPRIT uses ObsPy to manage data input/output and manipulation. The specified data must be compatible with obspy, and the output data will be in an Obspy Stream format.
```python
hvsr_data = sprit.fetch_data(
    params, #Dictionary containing appropriate parameters
    inv=None, #Inventory file. ONLY NEEDED IF NOT ALREAY CONTAINED IN THE DICTIONARY SPECIFIED IN THE _params_ PARAMETER
    source='file', #The type of source from which the data is being read (can be 'file', 'raw', 'dir', or 'batch' (see [API Documentation](https://rjbalikian.github.io/SPRIT-HVSR/main.html#sprit.fetch_data)))
    trim_dir=None, #Directory to export data trimmed to specified start/end times (in case file is larger, but analysis only takes place over subset)
    export_format='mseed', #Format for export, if trim_dir is not None
    detrend='spline', #Type of detrending to implement on data. detrend=False, will not detrend. Otherwise, see documentation for [SPRIT](https://rjbalikian.github.io/SPRIT-HVSR/main.html#sprit.fetch_data) and [ObsPy](https://docs.obspy.org/packages/autogen/obspy.core.trace.Trace.detrend.html))
    detrend_order=2 #Used with the obspy detrend method, as appropriate
    )

```

## sprit.trim_data()
trim_data() is used to manually trim data in a dictionary containing hvsr information read from fetch_data. 

This function can from the fetch_data() function itself, if an output is specified using the _trim_dir_ parameter.
```python
hvsr_data['stream'] = sprit.trim_data(
    params, # Dictionary of input parameters, originally specified using input_params()
    stream=None, # Stream object, if desired to manually specify stream (rather than read in from the params['stream'] value)
    export_dir=None, # Directory to export trimmed data
    export_format=None, #Format in which to export trimmed data (mseed by default)
    **kwargs #kwargs used by [obspy.core.stream.Stream.trim()](https://docs.obspy.org/packages/autogen/obspy.core.stream.Stream.trim.html) method
    )
```
Returns a trimmed ObsPy Stream object

# Generate Probabilistic Power Spectral Densities
## sprit.generate_ppsds()

# Remove Noise (if needed) and handle gaps
## sprit.remove_noise()

# Generate and Calculate H/V ratios
## sprit.process_hvsr()

# Find peaks in H/V Curve(s)
## sprit.check_peaks()

# Analyze and export
## sprit.hvplot()

## sprit.print_report()
