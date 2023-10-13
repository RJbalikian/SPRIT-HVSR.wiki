Below are some common issues that you may run into when installing and/or using the sprit python package.

# Macintosh/Apple/iOS Support
The sprit package has not been tested on Macintosh/iOS systems. 

# GUI Issues
## Issues with GUI on Linux and/or with conda environments
Currently, there are known issues with running the GUI on some linux devices and/or in some conda environments. Ubuntu seems to work and python virtual environments created using python -m venv <environment_name> seem to work as well. 

## Conflicting dependencies/pyqt versions
Sometimes, multiple versions of pyqt are installed and interfere with each other. You can see what packages are installed in your environment using the caommand `pip freeze`. You may be able to repair the sprit package by uninstalling all the packages that start with pyqt (`pip uninstall <package_name>`), uninstalling sprit (`pip uninstall sprit`), then reinstalling sprit (`pip install sprit --upgrade`). 

# Issues with Conda Environments

Currently, the only distribution source for the sprit package is Pypi (i.e., `pip install sprit`). This can be done within a virtual environment created by anaconda. However, you may run into issues with compatibility. Running the following lines of code in your terminal may help alleviate these issues:

* First, activate your conda environment:
`conda activate <your_conda_env_name>`

* Now, install and/or update pip (if using the install command does not work, try the update command):
`conda install pip`, and/or 
`conda update pip`

* Install sprit in your conda environment:
`python3 -m pip install sprit --upgrade` (in some cases, you may need to substitute `python` for `python3`

While still in your conda virtual environment in your terminal, you can run this command to ensure that sprit installed correctly:
`sprit --help`

This should print the options for the sprit command line interface.