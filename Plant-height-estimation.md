# <p align="center">
# ####Plant height estimation pipeline in R - CIMMYT 2020####

# ####Reference Volpato et al., 2020 in Frontiers: High throughput field phenotyping for plant height using UAV-based RGB imagery in wheat breeding lines: feasibility and validation

# ####R script to execute the plant height function####
# </p>


## Preparing your dataset

***

### Save all the DSM, DTM, and shapefile into the same directory to perform the analysis,
### Additionally, save on the same path the R scripts: [`PH_script.R`](https://github.com/volpatoo/HTP-via-drone-imagery/blob/master/UAV-HTP_PlantHeight/PH_script.R)  and  [`function_PH.R`](https://github.com/volpatoo/HTP-via-drone-imagery/blob/master/UAV-HTP_PlantHeight/function_PH.R)

### Install and import libraries needed
#### raster, rgdal, car, Hmisc, fBasics

<p align="center">
> **Calculate height from DSM and DTM** ---- Buffured shapefile

> Get the DSM filenames from all dates of one platform from the WD to the process

> Digital surface model generated from Pix4D throughout of the growth stage of vegetation 

> The name structure used must be like this: **cameramodel_site_date_dsm.tif**
</p>
