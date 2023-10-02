# Outline
The following basic steps are used when processing HVSR Data using SPRIT HVSR:
* Input parameters (including filenames)
* Read Metadata and Data
* Generate Probabilistic Power Spectral Densities
* Remove Noise (if needed) and handle gaps
* Generate and Calculate H/V ratios
* Find peaks in H/V Curve(s)
* Analyze and export

# Simple example workflow: sprit.run()
The `sprit` package is designed to be easily run with minimum inputs. If you have an existing seismic data file that does not need to be trimmed, edited, or have noise removed in any way, you can simply use:
```python
sprit.run(datapath='/path/to/file.mseed')
```

Even if you do not have data ready to go, you can experiment with the features using the provided sample data. There are a handful of sample files included (6 at the time of writing), and they may be accessed simply by using the string "sample" or "sample1" as the _datapath_ parameter (replace 1 with any number 1-6).

The simplest way to do this is:
```python
hvsrData = sprit.run(datapath="sample")
```
You can add parameters to `sprit.run()` or use your variable hvsrData to get further reports, plots, or other outputs. For example, the following code shows two ways to get a plot and a printed report from the sample data:

```python
#Method 1: add sprit.run() parameters
hvsrData = sprit.run(datapath="sample2", report_format=['plot', 'print'])
```

```python
#Method 2: use the get_report() method on the hvsrData variable itself
hvsrData = sprit.run(datapath="sample2")
hvsrData.get_report(report_format=['plot', 'print'])

```

The sample data can also be used in batch mode with the following code:

```python
hvsrBatchData = sprit.run(datapath="sample", source='batch') #In the code above, source was set to the default value: source='file'
hvsrData.get_report(report_format='print') #This will display a series of reports
```

For more information on how to use the sample data, see the [Using the Sample Data](https://github.com/RJbalikian/SPRIT-HVSR/wiki/Using-the-Sample-Data) wiki page.

The `sprit.run()` command takes as inputs any of the keyword parameters of the functions specified below (see the API documentation for these functions for more information about their parameters. Or, if you use `verbose=True` in the `sprit.run()` function, it will print each function and the parameters that were passed to them):

The sprit.run() function calls the following functions. This is also the recommended order/set of functions to run to process HVSR using SpRIT. Links to the API documentation for each function are given below

| Function | Description |
|----------|-------------|
| [input_params()](https://rjbalikian.github.io/SPRIT-HVSR/sprit_hvsr.html#sprit.sprit_hvsr.input_params) | The datapath parameter of input_params() is the only required variable, though others may also need to be called for your data to process correctly |
| [fetch_data()](https://rjbalikian.github.io/SPRIT-HVSR/sprit_hvsr.html#sprit.sprit_hvsr.fetch_data)| the source parameter of fetch_data() is the only explicit variable in the sprit.run() function aside from datapath and verbose. Everything else gets delivered to the correct function via the kwargs dictionary |
| [remove_noise()](https://rjbalikian.github.io/SPRIT-HVSR/sprit_hvsr.html#sprit.sprit_hvsr.remove_noise) | by default, the kind of noise removal is remove_method='auto'. See the remove_noise() documentation for more information. If remove_method is set to anything other than one of the explicit options in remove_noise, noise removal will not be carried out. |
| [generate_ppsds()](https://rjbalikian.github.io/SPRIT-HVSR/sprit_hvsr.html#sprit.sprit_hvsr.generate_ppsds) | generates ppsds for each component, which will be combined/used later. Any parameter of [obspy.signal.spectral_estimation.PPSD()](https://docs.obspy.org/packages/autogen/obspy.signal.spectral_estimation.PPSD.html) may also be used as a parameter to this function |
| [process_hvsr()](https://rjbalikian.github.io/SPRIT-HVSR/sprit_hvsr.html#sprit.sprit_hvsr.process_hvsr) | This is the main function processing the hvsr curve and statistics. The hvsr_band parameter sets the frequency spectrum over which these calculations occur. |
| [check_peaks()](https://rjbalikian.github.io/SPRIT-HVSR/sprit_hvsr.html#sprit.sprit_hvsr.check_peaks) | This is the main function that will find and 'score' peaks to get a best peak. The parameter peak_freq_range can be set to limit the frequencies within which peaks are checked and scored. |
| [get_report()](https://rjbalikian.github.io/SPRIT-HVSR/sprit_hvsr.html#sprit.sprit_hvsr.get_report) | This is the main function that will print, plot, and/or save the results of the data. |
| [export_data()](https://rjbalikian.github.io/SPRIT-HVSR/sprit_hvsr.html#sprit.sprit_hvsr.export_data) | this function exports the final data output as a pickle file (by default, this pickle object has a .hvsr extension). This can be used to read data back into SpRIT without having to reprocess data. |




# Example workflow: Running functions individually
Assuming the input data is correctly specified, this code can be used to rapidly and fully process an HVSR site.

This code is looking for a single .mseed file containing all three components generated by a Raspberry Shake instrument (this is not the default output, see the ["Working with Raspberry Shake Data"](https://github.com/RJbalikian/SPRIT-HVSR/wiki/Working-with-Raspberry-Shake-Data) page).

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

# Remove Noise (if needed) and handle gaps
Data gaps are handled automatically with SPRIT. Gaps in data can cause issues with the Obspy interface, which uses a numpy masked array to indicate where data does not exist. However, many Obspy functions cannot handle masked arrays, so raise errors if data with gaps is read in.
In the SPRIT pacakge, where gaps need to be addressed, the data are split into separate traces between all gaps (using the stream.split() method in Obspy), then recombined back into 3 traces for their appropriate channel (using the stream.merge() method in Obspy). By default, the _skip_on_gaps_ parameter in the obspy.signal.spectral_estimation.PPSD() function is set to True. One of the leading papers on HVSR uses the equivalent of skip_on_gaps=False, which fills gaps with a 0 value, resulting in outlier PPSDs that will likely need to be dealt with. However, skip_on_gaps=True also often produces outlier PPSDs (though not as many).
## sprit.remove_noise()
```python
hvsr_data = sprit.remove_noise(
    input, #Input object, usually dictionary output from fetch_data()
    kind='auto', #What kind of noise removal to use. See [API Documentation](https://rjbalikian.github.io/SPRIT-HVSR/main.html#sprit.remove_noise) for options
    sat_percent=0.995, #If _kind_='saturation threshold' (or 'auto'), value (percentage, out of 1) to use as saturation threshold
    noise_percent=0.80, #If _kind_=;noise threshold' (or 'auto'), value (percentage, out of 1) to use as noise percentage
    sta=2, #if _kind_='antitrigger' (or 'auto'), short-term-average window size (in seconds) to use
    lta=30, #if _kind_='antitrigger' (or 'auto'), long-term-average window size (in seconds) to use
    stalta_thresh=[0.5,5], #if _kind_='antitrigger' (or 'auto'), lower and upper stalta threshold values to use
    warmup_time=0, #if _kind_='warmup' or 'buffer', time at start of stream to remove for instrument warmup
    cooldown_time=0, #if _kind_='cooldown' or 'buffer', time at end of stream to remove for instrument cooldown
    min_win_size=1 #minimum window size (in seconds) to use for valid (not noise) window
    )
```
Returns a dictionary like hvsr_data, if dictionary input

Can also be used with an obspy stream, in which case it will return an obspy stream

# Generate Probabilistic Power Spectral Densities
## sprit.generate_ppsds()
```python
hvsr_data = sprit.generate_ppsds(
    params, #Input parameters, output from fetch_data() or remove_noise()
    remove_outliers=True, # Whether to remove outlier ppsds after processing
    outlier_std=3, #Standard devition to use to remove outlier ppsds, if remove_outliers=True
    verbose=False, #Whether to print processing information to terminal
    **ppsd_kwargs #keyword arguments that will be directly passed to obspy.signal.spectral_estimation.PPSD()
    )
```
Returns a dictionary like hvsr_data, with much more ppsd information. 

# Generate and Calculate H/V ratios
## sprit.process_hvsr()

```python
hvsr_data = sprit.process_hvsr(
    params, #Input dictionary, as output from generate_ppsds()
    method=3, #Method to use for combining horizontal components (see [API Documentation](https://rjbalikian.github.io/SPRIT-HVSR/main.html#sprit.process_hvsr))
    smooth=True, #Whether to smooth output H/V Curve
    freq_smooth='konno ohmachi', #Type of smoothing to use along frequency axis before processing
    f_smooth_width=40, #Parameter used by _freq_smooth_ to indicate how much smoothing to do (values mean different things depending on type of smoothing used)
    resample=True, #Whether to resample the output H/V curve to add more resolution
    remove_outlier_curves=True, #Whether to remove outlier H/V curves
    outlier_curve_std=1.75, #Standard deviation to use for outlier curve removal, if _remove_outlier_curves_=True
    verbose=False #Whether to print information about processing to terminal
    )
```
Returns a dictionary like _params_, but with H/V curve information.

# Find peaks in H/V Curve(s)
## sprit.check_peaks(

```python
sprit.check_peaks(
    hvsr_dict, #Input dictionary, output from process_hvsr()
    hvsr_band=[0.4, 40], #Final hvsr_band to use for peak search (can be smaller than original hvsr_band used for processing)
    peak_water_level=1.8 #Peak value to use to get rid of peaks resulting from water table (?)
    )
```
Returns dictionary like hvsr_dict, but with additional ['Best Peak'] key with only information about the best picked peak

# Analyze and export
## sprit.hvplot()
```python
sprit.hvplot(
    hvsr_dict, #Input dictionary, as output from check_peaks()
    kind='HVSR', #String containing formatting for types of charts to use and what to include. See [Examples: HVPlot](https://github.com/RJbalikian/SPRIT-HVSR/wiki/Examples:-HVPlot) or [API Documentation](https://rjbalikian.github.io/SPRIT-HVSR/main.html#sprit.hvplot) for details
    use_subplots=True, #Whether to separate the charts into subplots (True) or separate figures (False)
    xtype='freq', #Not currently used, only frequency is supported (not period)
    fig=None, #Used to specify an existing figure to use for the chart, if desired
    ax=None, #Used to specify an existing axis to use for the chart, if desired
    return_fig=False, #Whether to return the figure
    save_dir=None, #Directory to save figure (not currently used)
    save_suffix='', #Suffix to use when saving figure (not currently used)
    show=True, #Whether to show the chart (True), or just process/export it
    **kwargs #Keyword arguments to use, varies depending on which type of chart is being used (see _kind _parameter)
    )
```
Returns figure if _return_fig_=True.

## sprit.print_report()
```python
sprit.print_report(
    hvsr_data, #Dictionary with H/V data to work with (output from check_peaks())
    export='', #Where to export report (not yet implemented)
    format='print', #Format of report (currently only 'print' and 'csv' implemented)
    save_figs=None #Not currently used
    )
```