# Tromino Yellow 3G+

## Summary
A summary of the basic steps for downloading and processing Tromino data is below:

> 1) Export data from instrument
>    a) Open GRILLA with Tromino plugged into computer
>    b) Import data from Tromino
>    c) Find project/folder where data is stored
> 2) Read data into SpRIT and process

## Export steps
### Grilla Database
Plug the Tromino instrument into a computer with the GRILLA license installed and open GRILLA.

The main GRILLA page is the database view. This shows a list of data traces, usually organized by project. The first time GRILLA was opened (or manually later), a directory was selected to house the Grilla databse. This is stored as a folder called "GRILLADB"

That folder usually contains a folder called "Traces". In the traces is a series of folders, each corresponding to a project. In each project folder is a series of folders, each corresponding to a single data point/trace/partition.

So, if you your GrillaDB folder is saved on the `/home/data/` on your computer, and you have a project called "Urbana" and a site collected in partition 25, you will have the following path/directory structure to your data (the numbers following the "GRILLA25" have to do with date and time of processing or acquisition):

`/home/data/GrillaDB/Traces/Urbana/GRILLA25 11-Jun-2025 15-12-13 443/`

In the folder with your data, you will usually find a .ass and a .trc file. The .trc file is the file that contains your data. This is the file that you will point to with your `input_data` parameter of `sprit.run()`.

### Import traces
Click the import traces button.



## Processing Tromino 3G+ Data in SpRIT


## Processing Tromino data in GRILLA
When processing Tromino data in GRILLA