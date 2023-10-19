Plotting of the input seismic data and the calculated HVSR data can be done in several ways. Plotting the data is also a key part of the manual noise removal process (which is done using `sprit.remove_noise(hvsr_data, kind='manual')`.

For most of these, a key component plotting is the plot_type string specification. This is also explained in detail below


These plotting options are explained in detail below, but in summary, they include:

* sprit.fetch_data(plot_input_stream=True)
* sprit.plot_hvsr()
  * plot_type String Specification
* sprit.get_report(hvsr_results, report_format='print')

# plot_input_stream Option
The plot_input_stream parameter is part of the sprit.fetch_data() function. If set to True, an input plot is shown, showing the raw streams of each component, and a spectrogram of the Z component (by default). An example of that plot is shown below:

![PlotOutput_plot_input_stream](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/8e8a4c73-36e7-4044-85e1-fc472b6f7727)

# plot_hvsr() Function
The [sprit.plot_hvsr()](https://rjbalikian.github.io/SPRIT-HVSR/main.html#sprit.plot_hvsr) function is the main plotting function in the sprit package. Many of the other plotting functions in the sprit package call this function as part of their implementation. There are many parameters that can be 

## plot_type String Specification
For plot_hvsr() and the functions and methods that utilize this function, `plot_type` can be passed as a parameter with a string specification of the kind of plot to use. Be default, this is `plot_type='HVSR ann p C+ ann p SPEC'`. 

The parsing of this plot_type specification string is done in the following way:
* Anywhere from 1-3 plots can be plotted at once. The three types of plots are:
  * HVSR plot: the main plot of the HVSR curve.
  * Component: the plot of the spectral power of each the 3 components of the measurement: Vertical (Z), East (E), and North (N). This plot may be superimposed on the HVSR plot or plotted separately (see below for details).
  * Spectrogram: a plot of the "spectrogram" of the amplitude of the H/V ratio over time, divided into windows of length `ppsd_length` (called in the generate_ppsds() function)
* Customization parameters are placed in the string immediately after the chart it should be applied to. The customization parameters are explained below. If the parameter appears in :
  * HVSR [can also use 'hv' or 'h'] - case insensitive
    * p: shows a vertical line at the "best" peak as calculated on the HVSR curve
    * ann: annotates the "best" peak on the HVSR Curve (displays a text box with the frequency of that peak)
    * t: shows the H/V curves for each individual time window of the data (which are combined/averaged to get the main HVSR curve
    * tp: shows the peaks of each individual time window H/V curve as a semitransparent bar (when there are many peaks at the same frequency, the bars appear darker)
    * all: show all the peaks calculated on the HVSR curve, including those not calculated to be the "best" curve
    * -s: do not display standard deviation windows around the main H/V curve (these are displayed by default)
  * Comp [can also use 'component', 'components', or 'c'] - case insensitive
    * '+' (no space after comp: e.g, comp+ or c+): if + is included, will put components on separate chart or subplot. Otherwise, puts it on the same chart/subplot as the HVSR plot (with a separate y-axis)
    * ann: same as HVSR
    * p: same as HVSR
    * -s: do not display standard deviation windows around the component power curves (these are displayed by default)
  * Spec [ can also use 'spectrogram' or 'specgram'] - case insensitive
    * ann: annotate best peak frequency
    * p : show best peak frequency as dotted horizontal line across all time windows

# get_report() Function (and report() method)
The [sprit.get_report()](https://rjbalikian.github.io/SPRIT-HVSR/main.html#sprit.get_report) function uses the plot_hvsr() function to create plots. These plots can also be exported easily from the get_report() function. (hvsr_results, report_format='plot') 

# plot() Method
The plot() method is called on an existing HVSRData or HVSRBatch object, unlike the sprit.plot_hvsr() and sprit.get_report() functions, which need to have an HVSRData or HVSRBatch object passed to them.

For example:
```python
hvsrData = sprit.run(datapath='sample', source='file')

#These will all produce the same plot:
#This is the plot() method called on a sprit data object
hvsrData.plot(**keyword_arguments)

#This is the plot_hvsr() function called directly from the sprit package, with a sprit object passed to it:
sprit.plot_hvsr(hvsr_data=hvsrData , **keyword_arguments)

#This is the get_report() function called directly from the sprit package, with a sprit object passed to it:
sprit.get_report(hvsr_results=hvsrData , **keyword_arguments)
```

All three of these plotting methods could be amended by passing plot_type with a valid plot_type string specification

# Examples:
`plot_type = 'HVSR ann p C+ ann p SPEC'` (this is the default option)
![PlotOutput_plot_type_HVSR ann p C+ ann p SPEC](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/07aad8ab-e51c-4ebc-8c43-31311c5534f8)

`plot_type = 'hvsr p t ann c+ p ann'`
![PlotOutput_plot_type_hvsr p t ann c+ p ann](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/2fe4947c-3548-47ad-a5d4-059b77ad5705)

`plot_type = 'HVSR ann p C SPEC'`
![PlotOutput_plot_type_HVSR ann p C SPEC](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/5bdefd7f-14f2-4179-96a3-fb4552e4f9fb)

`plot_type = 'HVSR tp ann t all p C+ ann p SPEC'`
![PlotOutput_plot_type_HVSR tp ann t all p C+ ann p SPEC](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/2d53d459-5bf9-4d07-b287-ca9b5f7e89c5)

