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
hvsr_inputs = input_params(dataPath, #Datapath is the filepath(s) to the data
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
## sprit.get_metadata()

## sprit.fetch_data()

## sprit.trim_data()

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
