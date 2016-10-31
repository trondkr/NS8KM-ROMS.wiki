## Welcome to the NS8KM-ROMS wiki!

### FINAL RAW ROMS FILES FROM 2010-2014 simulations are found on Hexagon in folder : /imr/vol5/NS8KM/DELIVERY2010-2014
### FINAL CONVERTED MMY FILES FROM 1993-2014 simulations are found on Hexagon in folder : /imr/vol5/NS8KM/DELIVERY1993-2014-FINALFILES-31102016/

## STEPS TO SETUP NS8KM:

## Download the source code


1. Download the source files for ROMS-ICE V37 (Kates version including sea-ice).
2. Download the three directories IS4DVAR, MAIN2009, and FORWARD and place on Hexagon. 
3. Move into the folder IS4DVAR/Forward/Run and edit the script build.sh to point to your source code (ROMS-ICE V37). 
 * Compile the is4dvar model on two CPUS by running:
    `./build.sh - j 2` 

 * When the compilation has finished, copy the file oceanM to MAIN2009/da_oceanM

 * Move into the folder FORWARD/Forward/Run and edit the script build.sh to point to your source code (ROMS-ICE V37). 
 * Compile the forward model on two CPUS by running:
    `./build.sh - j 2` 
 * When the compilation has finished, copy the file oceanM to MAIN2009/nl_oceanM
 
4. Change all paths to the current ones appropriate for you in runJobs.pbs and build.sh scripts.
5. Move into IS4DVAR and FORWARD and run compile. Move result files to MAIN2009

## Create forcing (each tool has separate description):

All of the forcing tools have a runcscript created for Hexagon (runM2R.sh) that you can use to start each tool.

* Create atmospheric forcing using the setup found here: [https://github.com/trondkr/romstools](https://github.com/trondkr/romstools)
* Create SST observation files from AVHRR using the tools found here: [https://github.com/trondkr/romstools/tree/master/CreateObsFileIS4DVAR](https://github.com/trondkr/romstools/tree/master/CreateObsFileIS4DVAR)
* Create tidal forcing using the tools found here: [https://github.com/trondkr/romstools/tree/master/CreateForcing-Atmos-Tides-Rivers/northsea_forcing_tides](https://github.com/trondkr/romstools/tree/master/CreateForcing-Atmos-Tides-Rivers/northsea_forcing_tides)
* Create ocean forcing files using model2roms found here: [https://github.com/trondkr/model2roms](https://github.com/trondkr/model2roms)
* Create the SSS forcing file using the command 'ncrename -v salt,SSS your_clim_filename.nc your_SSS_filename.nc'

## Edit the scripts

1. Edit the script submit_i4dvar_hexagon.sh in MAIN2009 appropriate for the simulations you want to do. 
 * Change the startdate (julian day relative to 1948.01.01)
 * Change the path to forcingfiles
2. Edit the scripts da_ocean_roms37.tmp and nl_ocean_roms37.tmp (in MAIN2009) and correct the paths to the forcing files


