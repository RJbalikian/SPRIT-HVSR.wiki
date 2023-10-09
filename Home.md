# Table of Contents

- [Introduction](#introduction)
- [Installation](#installation)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Introduction
SpRĪT (HVSR): Spectral Ratio Investigation Toolset (Horizontal Vertical Spectral Ratio)

The Horizontal to Vertical Spectral Ratio (HVSR) technique is a method used to analyze ambient seismic noise to calculate the dominant frequency at a site.

This package will allow ambient seismic data to be read in the most common seismic data formats, and will perform Horizontal Vertical Spectral Ratio (HVSR) analysis on the data. H/V analysis was standardized and popularized by the Site EffectS assessment using AMbient Excitations (SESAME) project, with a comprehensive final report issued in 2003.[1](https://github.com/RJbalikian/SPRIT-HVSR/wiki/Introduction#1) This SESAME project and its J-SESAME pacakge were crucial in the developing of the HVSR technique, and the outputs aided in the development of this software package.

This python package is built in large part off the Incorporated Research Institutions in Seismology (IRIS) Horizontal to Vertical Spectral Ratio (HVSR) processing package.[2](https://github.com/RJbalikian/SPRIT-HVSR/wiki/Introduction#2) Specifically, the computeHVSR.py tools that enable the ability to rank HVSR peaks, calculate data quality and peak quality, and the combining of the horizontal components was adapted directly from that package. Because the SpRĪT package is intended to be used to analyze data from rapid field data acquisitions (less than an hour per site), much of the IRIS package was adapted from daily to HV curve calculations to sub-hourly and even sub-minute HV calculations. Because there is limited data, there is no baseline to compare to, so that element is excluded from this package.

That version is intended to read data from the IRIS Data Management Center (DMC) MUSTANG online service,[3](https://github.com/RJbalikian/SPRIT-HVSR/wiki/Introduction#3) which is a toolbox that provides processes for enabling data quality analysis services to data archived in the DMC. For example, a simple service query can extract power spectral density estimates, noise spectrograms, H/V plots, etc.

For guidelines on acquisition, processing, and interpration of H/V data, see: http://sesame.geopsy.org/Papers/HV_User_Guidelines.pdf.

## Installation
SpRĪT is packaged in the pypi package respository. In order to install the latest version, simply use:

`pip install sprit`

SpRĪT is still a work-in-progress. If sprit is already installed and/or you would like to ensure you have the most up-to-date release, use:

`pip install sprit --upgrade`

## Usage
SpRĪT can be used directly using a python API, using a graphical user interface (GUI), or using a command-line interface (CLI).

If you are just learning how to use SpRĪT, the Python API and the API documentation are the recommended places to begin.
 
See the appropriate section for workflows for each interface option(s):
* [Python API](https://github.com/RJbalikian/SPRIT-HVSR/wiki/Workflow:-Python-API)
* [Graphical User Interface (GUI)](https://github.com/RJbalikian/SPRIT-HVSR/wiki/Workflow:-Graphical-User-Interface)
* [Command Line Interface (CLI)](https://github.com/RJbalikian/SPRIT-HVSR/wiki/Workflow:-Command-Line-Interface)

Also see more information at the API Documentation page [here](https://rjbalikian.github.io/SPRIT-HVSR/main.html).

## Troubleshooting

This package is still a work in progress. Any feedback is appreciated, but may not be able to be implemented. Please use the Issues tab to report any issues.

## License

MIT license