Welcome to the NS8KM-ROMS wiki!

## Download the source code

* Download the source files for ROMS-ICE V37 (Kates version including sea-ice).
* Download the three directories IS4DVAR, MAIN2009, and FORWARD and place on Hexagon. 
* Change all paths to the current ones appropriate for you in runJobs.pbs and build.sh scripts.
* Move into IS4DVAR and FORWARD and run compile. Move result files to MAIN2009

## Create forcing:

All of the forcing tools have a runcscript created for Hexagon (runM2R.sh) that you can use to start each tool.

* Create atmospheric forcing using the setup found here: [https://github.com/trondkr/romstools](https://github.com/trondkr/romstools)
* Create SST observation files from AVHRR using the tools found here: [https://github.com/trondkr/romstools/tree/master/CreateObsFileIS4DVAR](https://github.com/trondkr/romstools/tree/master/CreateObsFileIS4DVAR)
* Create tidal forcing using the tools found here: [https://github.com/trondkr/romstools/tree/master/CreateForcing-Atmos-Tides-Rivers/northsea_forcing_tides](https://github.com/trondkr/romstools/tree/master/CreateForcing-Atmos-Tides-Rivers/northsea_forcing_tides)
* Create ocean forcing files using model2roms found here: [https://github.com/trondkr/model2roms](https://github.com/trondkr/model2roms)
* Create the SSS forcing file using the command 'ncrename -v salt,SSS your_clim_filename.nc your_SSS_filename.nc'

## Edit the scripts

* Edit the script submit_i4dvar_hexagon.sh in MAIN2009 appropriate for the simulations you want to do. 
*Change the startdate
*Change the path to forcingfiles
* Edit the scripts da_ocean_roms37.tmp and nl_ocean_roms37.tmp (in MAIN2009) and correct the paths to the forcing files


