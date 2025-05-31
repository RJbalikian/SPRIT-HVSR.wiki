The basic summary for processing data from a Raspberry Shake 3D instrument is outlined below:

# Summary
> 1) Copy/Export data archive from Raspberry Shake to your PC. A few options for doing this include
>     * Copy using FileZilla
>     * Copy using command-line tools
>     * Copy data acquired using the SpRIT-adjacent [HVSR Script](https://github.com/RJbalikian/SPRIT-HVSR/tree/main/sprit/resources/hvsrscripts)
> 2) Process the data using SpRIT. This can be done in multiple ways, including:
>     * Process data acquired using the SpRIT-adjacent [HVSR Script](https://github.com/RJbalikian/SPRIT-HVSR/tree/main/sprit/resources/hvsrscripts)
>     * Process data from a directory with the three files for the channel-day 
>     * Process data directly from a copy of the on-board, [BUD-formatted](https://ds.iris.edu/ds/newsletter/vol3/no3/249/bud-an-online-buffer-of-uniform-data-and-how-it-works/) archive.
 
# Data export
## FileZilla
[information forthcoming]

## Secure Copy Protocol (SCP) command-line tool
```shell scp -r "myshake@rs.local:/opt/data/archive/YEAR/AM/STATION" "/path/to/directory/on/your/PC/"```

## Copying Data acquired using HVSR Script
[information forthcoming]

# Data processing
## Data from HVSR Script
[information forthcoming]

## Data from Shake archive
[information forthcoming]

## Data into single directory
[information forthcoming]
