# *Experimental Notice*

The graphical user interface (GUI) has been tested on several Windows and Linux systems, but has had issues on some Linux systems. It has not been tested on iOS systems. 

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
To access the sample data in the GUI, simply type "sample" or "sample1" "sample2"..."sample6" in the Data filepath box in the Input tab. This will read sample data (there are 6 sample files. "sample" defaults to "sample1". Select "Batch" for the Source type radio button at the 5op of the Input tab to do analysis on all 6 files at once in batch mode).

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
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/8d2cb120-9612-4603-8a6f-b6ceaa44cd72)

## Preview tab
The Preview tab is intended to allow a visual inspection of the data before proceeding with processing steps. This is where you will land if you select the "Read Data" button on the Input tab.
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/ce7d2f94-c372-46b3-bb43-24c0d7dbbbdc)

## Noise tab
The Noise tab allows you to carry out noise removal via `sprit.remove_noise()` before moving to the next stages of analysis. The main chart in this tab has a spectrogram of the "Z" component of the data, as well as a raw stream of all three components below it.

You may select parameters and then push the "Update Noise Windows." Additionally, you can manually select windows to remove by clicking on the chart area (You can click on any of the four charts). Left-click to begin a window (a line will draw where you clicked). Left click to end that window and your window will appear. All data within that window will be removed from later analysis. To delete a window, right click anywhere in the window you have created.

If there are gaps in the input data, they will show up as red bars on all four plots.
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/45e8c43c-890f-43f7-b36f-76be9ac52769)

## Settings tab
The settings tab contains multiple sub-tabs for selecting settings and parameters for various aspects of the sprit package. 

### PPSD Settings subtab
The PPSD Settings subtab contains parameters and settings to be adjusted for the `sprit.generate_ppsds()` function. Since this function calls the `obspy.signal.spectral_estimation.PPSD()` class, it also includes the parameters to read into that class instance.
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/fb69badb-c915-49da-b4f2-c2274004431b)

### HVSR Settings subtab
The HVSR Settings subtab contains parameters and settings to be adjusted for the `sprit.process_hvsr()` and `sprit.check_peaks()` functions. The default values are filled in for you. The actual python calls are displayed on the bottom half of the tab.
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/c314c225-15ea-44bd-aa77-8946464b1cf3)

### Plot Settings subtab
The Plot Settings subtab contains settings for updating the plot in the Results tab. This is the equivalent of changing parameters for the `sprit.plot_hvsr()` function. The actual python call for the `sprit.plot_hvsr()` function is displayed on the bottom part of the tab.
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/8f02f3ed-860a-45ec-9f49-654ef45dcb06)

## Log tab
The Log tab contains the information for all actions performed during the current session, which is since you've opened the gooey window. This is roughly equivalent to including verbose=True as an argument to many of the function calls. It also contains the print output of the report for data that is processed (i.e., `sprit.get_report(*args, report_format='print', **kwargs)`
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/b8183acd-15d3-43e4-8b0d-67da692efb13)

## Results tab
The Results tab contains a modified version of the print report and the plot report. A CSV report can also be exported from here (future feature).
![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/ff08f56b-ca2d-4e70-93eb-29d5deab0a1d)


