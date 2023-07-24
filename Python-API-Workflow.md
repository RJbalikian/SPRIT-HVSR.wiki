# Outline
The following basic steps are used when processing HVSR Data using SPRIT HVSR:
* Input parameters (including filenames)
* Read Metadata and Data
* Generate Probabilistic Power Spectral Densities
* Remove Noise (if needed) and handle gaps
* Generate and Calculate H/V ratios
* Find peaks in H/V Curve(s)
* Analyze and export

# Simple example workflow
```python
dPath = r"path/to/data.mseed"
input_parameters = sprit.input_params(
    dataPath=dPath
    metaPath = '', #not specified, will use default, packaged data for Raspberry Shake
    site='HVSR Site of Interest',
    station='ABC12'
    instrument='RS' #can also use 'Raspberry Shake' to indicate raspberry shake is being used
    channels=['EHZ', 'EHN', 'EHE'], #These are the channels used by raspberry shake
    lon = -88.2290526,
    lat =  40.1012122,
    elevation = 755
    hvsr_band=[0.4,40] #Will only process data between 0.4 Hz and 40Hz
    )
#Get metadata and data
input_parameters= sprit.get_metadata(input_parameters) #Using Raspberry Shake, so it will be default read in the packaged Raspberry Shake metadata
hvsr_data = sprit.fetch_data(params=input_parameters, source='file') #source=file means we already have a single file just to read in with all 3 channels

#Remove 'noisy' data from large amplitude transients, for example
hvsr_data = sprit.remove_noise(input=hvsr_data, kind='auto') #automatically removes bad windows (see API for more details)

#Generate the Probabilistic Power Spectral Density data using Obspy
hvsr_dict= sprit.generate_ppsds(params=hvsr_dict, 
    stream=hvsr_dict['stream'], 
    ppsd_length=20, #How long each processing window should be, in seconds for each individual HVSR curve
    overlap=0.1, #How much to overlap each processing window
    period_step_octaves=0.5, #How much to discretize the period/frequency steps (lower value = higher resolution along the frequency/period axis)
    remove_outliers=True, #Whether to remove hvsr curves that are obviously bad after generating PPSDs
    outlier_std=1.5)

#Calculate the H/V data from the PPSDS
hvsr_dict = sprit.process_hvsr(params=hvsr_dict, 
    method=4, #Which method should be used to combine the horizontal (E and N, usually) components
    freq_smooth=False, #Whether to smooth the input PPSDS along the frequency/period axis before processing
    resample=False, #Whether to resample the H/V curve along the frequency/period axis after processing
    smooth=3, #Whether to smooth the H/V curve along the frequency/period axis after processing
    remove_outlier_curves=False #Whether to remove outlier curves after processing
    )

#Find the best peak in the H/V curve
hvsr_dict = sprit.check_peaks(hvsr_dict=hvsr_dict)

#Visualize and analyze processed data
print(hvsr_dict['Best Peak']) #Print information about the best peak identified by SPRIT to terminal
sprit.hvplot(hvsr_dict, 
    kind='hvsr p t ann c+ p ann spec', #Input string specifying which plots to plot and what to include on them. See [hvplot documentation](https://rjbalikian.github.io/SPRIT-HVSR/main.html#sprit.hvplot)
    cmap='turbo', 
    peak_plot=False)
```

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
