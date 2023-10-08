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

* Input: parameters for `sprit.input_params()` and `sprit.fetch_data()`
* Preview: displays the information for the seismic data stream that has been read in (blank until either the Read or Run button is selected).
* Noise: parameters for excluding data and ppsd time windows from HVSR analysis. (parameters for `sprit.remove_noise()`)
* Settings: parameters to adjust for the HVSR processing functions (`sprit.generate_ppsds()`, `sprit.process_hvsr()`, and `slrit.check_peaks()`)
* Log: a printed log of all analysis steps carried out during current session (since the GUI window has been opened). This is similar to the output from `verbose=True` in most of the functions.
* Results: peak analysis and plot results are displayed. In batch mode, the different sites can be selected and displayed in this tab as well.