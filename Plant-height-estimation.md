 <p align="center">
 Plant height estimation pipeline in R - CIMMYT 2020

Reference Volpato et al., 2020 in Frontiers: High throughput field phenotyping for plant height using UAV-based RGB imagery in wheat breeding lines: feasibility and validation

  </p>

# R script to execute the plant height function

> FUNCTION to calculate the difference between the DTM and DSM to get the CSM AKA plant height raster

> INPUTS are the filenames of the rasters (DSM, DTM) and the suffix to add to the DSM filename as output file

> Returns the generated CSM filename

## Preparing your dataset

***

### Save all the DSM, DTM, and shapefile into the same directory to perform the analysis,
### Additionally, save on the same path the R scripts: [`PH_script.R`](https://github.com/volpatoo/HTP-via-drone-imagery/blob/master/UAV-HTP_PlantHeight/PH_script.R)  and  [`function_PH.R`](https://github.com/volpatoo/HTP-via-drone-imagery/blob/master/UAV-HTP_PlantHeight/function_PH.R)

### Install and import libraries needed
#### raster, rgdal, car, Hmisc, fBasics

<p align="center">
Calculate height from DSM and DTM ---- Buffured shapefile

> Get the DSM filenames from all dates of one platform from the WD to the process

> Digital surface model generated from Pix4D throughout of the growth stage of vegetation 

> The name structure used must be like this: **cameramodel_site_date_dsm.tif**
</p>

> The script will run and first generate the CSM using the DTM (terrain) and DSM (vegetation)
**CSM = DSM - DTM** (_Resample the DTM to match the DSM pixel by pixel at the exact location_)

> Iterate through all the plots to EXTRACT the PH from CSM, using the ID list of the plots

> Get a specific percentile to use as threshold (**the percentile can be handled according to user**)

> The user also can obtain the average and median values from the CSM inside each plot (ROI)

### The end

> Save list of plant height to disk as .CSV text file for each CSM (columns) and plots (lines)