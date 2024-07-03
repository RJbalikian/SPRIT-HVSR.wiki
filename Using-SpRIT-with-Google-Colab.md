# Introduction 
Google Colab is a service from Google that allows you to run write and execute Python in your browser. It creates a temporary linux virtual private machine (i.e., a virtual computer of sorts) on a Google server that has many python packages preinstalled. You are able to access this computer via a jupyter notebook, in which you can run python code. These notebooks and python code can be shared, but the actual data and files are deleted/recycled after each use, so any data you wish to retain must be exported first.

Google Colab can be accessed here: [https://colab.research.google.com/](https://colab.research.google.com/)

(after accessing for the first time with your Google account, you should be able to create a Google colab notebook from Google Drive itself, see image)

![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/2c152788-f6ac-4f9e-aec7-e0962f74b12c)

# Is Google Colab right for you?
Some of the benefits of using Google colab are:

* Little configuration required
* Python and many standard data analysis packages are already installed
* Basic access is free of charge
* Easy sharing
* Relatively easy integration with Google drive
* Can be run on any device with a modern browser (no mobile app, but can be run from a browser)

Potential negatives:
* A Google account is needed
* Accessing files on a local computer is burdensome
    * (Data must first be uploaded to a Google drive, which then must be mounted; or just uploaded to the kernel. No direct access to local files)
* Python versions may change without warning (older versions are difficult to access)
* Must be run somewhere with internet access

# Instructions
## Step 1. Set up Google Colab
In order to set up Google Colab in your Google Drive account, you first need to visit [https://colab.research.google.com/](https://colab.research.google.com/) and sign in with your Google account. This will enable you to create Colab notebooks in you Google Drive. You can also open a Colab notebook as well.

After you do this, you can open any folder in your Google Drive and create a colab notebook. 

![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/2c152788-f6ac-4f9e-aec7-e0962f74b12c)

## Step 2. Start a Colab Runtime
You can open a link to a Colab notebook or create your own. The first step is to create a code cell. This may have already been completed for you.

![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/0b5d42fd-66b3-440e-88be-15b723682488)

## Step 3. Install SpRIT in Your Runtime
You will need to use the python package installer command pip. You will also need to use a terminal command. To signify to the notebook that the command is a terminal command and not a python command, the line needs to be preceded with a `!` or `%`. The command to install packages via the python package index (Pypi) is `pip install <package-name>`. To install sprit, you will need to run a code cell with the following command:

`!pip install sprit`

Be sure to include the exclamation point at the start of the line.

## Step 4. Restart Runtime
One of the primary packages on which SpRIT depends is [Obspy](https://docs.obspy.org/), and it has a module called "signal," which is also the name of a module already installed in the Colab runtime. Because of this, you will need to restart the runtime in order to successfully use the SpRIT package. Usually, after you run the command in the previous step, a dialog will pop asking you to restart the session:

![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/ced62e9f-5566-48a2-9399-161a37eec618)

Click the "Restart session" button. 

If this dialog does not appear, go to the Runtime Menu and select Restart session:

![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/57400a99-04d4-43f7-87af-6f560e760a87)

Only after you restart the session are you ready to use SpRIT in the Colab environment.

## Step 5. Use SpRIT to process HVSR data

To create a new code cell, hover your mouse over the center of the screen just below/between existing code cells. Select the "Code +" button.

![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/26b1a043-df8b-40d9-a8c1-c3e051e7c896)

You can now test that the installation was successful by processing some sample data:

```python
hvsrData = sprit.run("sample")
```

To process your own data, you will need to upload data to your runtime. 

For data on your local machine, click the Files icon on the left of your colab notebook. You can then upload files to your session storage.

![image](https://github.com/RJbalikian/SPRIT-HVSR/assets/46536937/e1246ef7-6a85-4784-8808-e84f52ee8d81)

The home directory is "/content". You can right click on any file to copy its filepath. If the data is formatted correctly, you can process the data using:

`hvsrData = sprit.run("/content/path/to/data.mseed")` 

See the [SpRIT documentation[(https://sprit.readthedocs.io/en/latest/) for more information on the SpRIT package and the sprit.run() function. You can also use the python command `help()` for any function. For example, `help(sprit.run)`
 
# Examples
An example Google Colab notebook can be viewed [here](https://colab.research.google.com/drive/1iEyJclHPmeuOWTkYYteukYr4sfk1LmFH?usp=sharing). This notebook has several examples for how to use SpRIT to process HVSR data.
