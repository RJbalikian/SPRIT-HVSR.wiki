# *Experimental Notice*

There are currently two versions of the graphical user interface (GUI). The main GUI is a windowed application that runs in its own window. It contains plots and charts and needs no coding to run.

The second GUI is intended to be run in a Jupyter notebook. It opens a set of ipywidgets that will allow you to run the underlying HVSR code, with no coding (except the code needed to start the GUI: `sprit.gui(kind="notebook")` or `sprit.gui("nb")`). This uses the plotly package to create plots. These plots are interactive, and values of the plotted data can be accessed by hovering over the plot. These plots can be exported as .png files using the camera icon on each plot:
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/811498e9-b032-4eaa-9ae9-a77d20e5b41b)


The main graphical user interface (GUI) has been tested on several Windows and Linux systems, but has had issues on some Linux systems. It has not been tested on iOS systems. Check the [Troubleshooting page](https://github.com/RJbalikian/SPRIT-HVSR/wiki/Troubleshooting) if you run into issues to see if it is addressed there. The notebook version of the GUI has been tested and works in a Visual Studio Code notebook environment and in Google Colab. The Google Colab environment only allows limited use of this version (no graphing capacity) and only in playground mode.

There is a plan to make the graphical user interface accessible as an executable file without a python installation, but that has not yet been implemented.

# Introduction
A graphical user interface (GUI) is an application with a window with buttons, text entries, etc. that can be operated with a mouse and keyboard. For sprit, it enables use of the package without any coding. 

The graphical user interface (GUI) uses the tkinter module, part of the python standard library. The GUI can be started from both the code and command line interfaces:

Python:
```python
sprit.gui()
```

Command Line:
```shell
sprit gui
```

# Sample Data
To access the sample data in the GUI, simply type "sample" or "sample1" "sample2"..."sample6" in the Data filepath box in the Input tab. This is the default in the notebook version. This will read sample data (there are 6 sample files. "sample" defaults to "sample1". Select "Batch" for the Source type radio button at the 5op of the Input tab to do analysis on all 6 files at once in batch mode).

# Usage
The GUI has several tabs and menus. Each tab allows manipulation of the parameters for the different functions necessary for the HVSR analysis. The tabs include:

* Input Params: parameters for `sprit.input_params()` and `sprit.fetch_data()`
* Preview: displays the information for the seismic data stream that has been read in (blank until either the Read or Run button is selected).
* Noise: parameters for excluding data and ppsd time windows from HVSR analysis. (parameters for `sprit.remove_noise()`)
* Settings: parameters to adjust for the HVSR processing functions (`sprit.generate_ppsds()`, `sprit.process_hvsr()`, and `slrit.check_peaks()`)
* Log: a printed log of all analysis steps carried out during current session (since the GUI window has been opened). This is similar to the output from `verbose=True` in most of the functions.
* Results: peak analysis and plot results are displayed. In batch mode, the different sites can be selected and displayed in this tab as well.

Each tab shows the equivalent python call for the settings and parameters you have selected. 

At the bottom of most of the tabs are buttons for processing data. On the Input tab, there is a _**Read Data**_ button and _**Run**_ button. The _**Read Data**_ button performs the `sprit.input_params()` and `sprit.fetch_data()` functions with the parameters you have selected on that tab. This will take you to the _**Preview**_ tab where you can preview the data you have read in. You may then choose to go to the _**Noise**_ tab to do noise removal via the `sprit.remove_noise()` function or to click the _**Run**_ button to perform the rest of the HVSR analysis (`sprit.generate_ppsds()` --> `sprit.process_hvsr` --> `sprit.check_peaks()`. Selecting the _**Run**_ button will take you to the _**Results**_ tab. 

## Input tab
The Input tab contains the parameters for inputting into the rest of the processing algorithm. Specifically, it enables selection of parameters for `sprit.input_params()` and `sprit.fetch_data()`
![GUI_InputTab](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/87793b10-daaf-4b80-9c68-ef5acc91f63a)

The notebook version is below. The accordions are the boxes with the arrows point to the left. Clicking any of those will reveal more available options. Notably, the Instrument Metadata accordion/section contains an option to read in the Instrument Settings file (.inst) created using `sprit.export_settings()` and the IO/Parameters accordion/section contains an option to read in a Processing Settings file (.proc), also created with `sprit.export_settings()`. The Read button simply reads in the data without processing it (`sprit.input_params()` and `sprit.fetch_data()`). The Run button runs the full processing algorithm for HVSR.
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/8bf43a18-fe00-400c-b30e-81417c35ace3)


## Preview tab
The Preview tab is intended to allow a visual inspection of the data before proceeding with processing steps. This is where you will land if you select the "Read Data" button on the Input tab.
![GUI_PreviewTab](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/99b17dda-ef39-4255-a4e6-0ff4c3c30fb8)

The notebook version of the Preview tab is divided into two subtabs: Data Preview and Noise Removal. The Data Preview tab simply shows a chart of the raw data. The Noise Removal tab has options for removing noisy data. The Update Noise Windows applies the settings from the Noise Removal subtab. The Run button runs the full processing algorithm for HVSR.
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/f65d7e0a-d977-4446-b6ef-ffa7cc41b328)


## Noise tab
The Noise tab allows you to carry out noise removal via `sprit.remove_noise()` before moving to the next stages of analysis. The main chart in this tab has a spectrogram of the "Z" component of the data, as well as a raw stream of all three components below it.

You may select parameters and then push the "Update Noise Windows." Additionally, you can manually select windows to remove by clicking on the chart area (You can click on any of the four charts). Left-click to begin a window (a line will draw where you clicked). Left click to end that window and your window will appear. All data within that window will be removed from later analysis. To delete a window, right click anywhere in the window you have created.

If there are gaps in the input data, they will show up as red bars on all four plots.
![GUI_NoiseTab](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/44eb4431-5e20-43f1-b586-2d900245605c)

The Noise tab is a subtab of the Preview tab in the notebook version.

## Settings tab
The settings tab contains multiple sub-tabs for selecting settings and parameters for various aspects of the sprit package. 

### PPSD Settings subtab
The PPSD Settings subtab contains parameters and settings to be adjusted for the `sprit.generate_ppsds()` function. Since this function calls the `obspy.signal.spectral_estimation.PPSD()` class, it also includes the parameters to read into that class instance.
![GUI_Settings_PPSD](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/8f14f9cd-7241-4f52-8293-9de7f2e51139)

The notebook version:
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/e606d133-b897-4c97-8ae1-d2613de7e36e)

## Outlier Settings subtab
This is currently only implemented in the notebook version. This enables the removal of windows where either the PPSD curve or the H/V curve is an outlier. Outliers can be removed using the Root Square Mean Error (RMSE) against the median curve value. 
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/a158368d-2895-45ad-b26a-237e6a29c494)


### HVSR Settings subtab
The HVSR Settings subtab contains parameters and settings to be adjusted for the `sprit.process_hvsr()` and `sprit.check_peaks()` functions. The default values are filled in for you. The actual python calls are displayed on the bottom half of the tab.
![GUI_Settings_HVSR](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/79d285bf-2781-4740-babc-42ab8d014e52)

The notebook version:
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/d8d95bc6-f9b7-4f64-b7b7-4c237ec2e71a)


### Plot Settings subtab
The Plot Settings subtab contains settings for updating the plot in the Results tab. This is the equivalent of changing parameters for the `sprit.plot_hvsr()` function. The actual python call for the `sprit.plot_hvsr()` function is displayed on the bottom part of the tab.
![GUI_Settings_plot](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/ee705c53-b1a3-4023-947e-2cf6fd941dd0)

The notebook version:
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/e8d02dc5-bd68-4fd4-b65d-0156bc5f66c8)


## Log tab
The Log tab 
contains the information for all actions performed during the current session, which is since you've opened the gooey window. This is roughly equivalent to including verbose=True as an argument to many of the function calls. It also contains the print output of the report for data that is processed (i.e., `sprit.get_report(*args, report_format='print', **kwargs)`
![GUI_LogTab](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/5563f081-585f-43e4-8eea-5825d1d765a5)

The notebook version:
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/e9b51b6c-0bf0-455b-8e84-8757fe8d5c8b)


## Results tab
The Results tab contains a modified version of the print report and the plot report. A CSV report can also be exported from here (future feature).
![GUI_ResultsTab](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/378e372c-1587-4df1-ba53-ec83c2ffc588)

The notebook version contains three subtabs for each time of report type: plot ("Plot"), print ("Peak Tests"), and csv ("Peak Table").
Plot:
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/a32d8986-c263-4352-8e16-dba38d73f91d)

Print:
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/26a90782-c371-4639-a8ee-2dfb1ae4bd3f)

CSV:
Note that the csv table can be exported to the path specified in the text field, or which can be selected using a file selection dialog, if available on your system.
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/e31a6c50-7ddb-4bf4-9750-c2e4432671ac)



