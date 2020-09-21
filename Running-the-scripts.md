## Choosing where to run the scripts

If at all possible, I suggest running them on an HPC system (particularly MSI). The reasons for this are two-fold.

1) It is bound to be **__*really*__** fast if you give it plenty of processors and memory. With 24 processors and 50GB RAM, the script runs in 10 +/- 1 minutes!

2) How parallelization is handled can be mysterious (at least to me!), and apparently differs across operating system versions in Mac. I have NOT tested the scripts on Windows, yet!

That said, making the scripts run on MSI **__*requires*__** two steps:

1) Loading the correct modules

```
module load gdal/2.3.2
module load proj/4.9.3
module load R/3.6.x
```

2) Requesting enough memory!

HPC systems aren't as nice as your laptop is about managing memory. If you exceed your request, your job will get killed. Reading the .tif files is pretty memory intensive and I would suggest requesting **__*AT LEAST*__** 40GB for your job.

## How the scripts work
The scripts are designed to be run from a single directory. If you've cloned/downloaded the git repo, this means you will need to add your orthomosaics and shapefile plots to the directory!

All parameter inputs are controlled by the [`control.file`](https://github.umn.edu/RIS-PepsiCo/drone_pkg/blob/master/control.file), which is processed directly by the [`matuRity_est.R`](https://github.umn.edu/RIS-PepsiCo/drone_pkg/blob/master/matuRity_est.R) file, which also loads the libraries and custom functions in [`functions_PM.R`](https://github.umn.edu/RIS-PepsiCo/drone_pkg/blob/master/functions_PM.R). Note that all libraries will be automatically downloaded on the first run of the script! I can't guarantee that will go smoothly, though!

Essentially, one just needs to specify the script to run!

## Running the scripts

### ONE BIG CAVEAT - I DO NOT KNOW IF THIS WILL WORK IN RSTUDIO!!!

Specifically, some of the behavior of the parallelization functions seems to not work.

#### Command line 
Some systems have default installations of R so it's probably best to specify which version you want.

In Mac/Linux it'd look like this
```
/usr/local/bin/Rscript matuRity_est.R
```

On Windows, something like the [workflow detailed here](http://datacornering.com/how-to-run-r-scripts-from-the-windows-command-line-cmd/) should do it
