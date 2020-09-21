## How the scripts work
The scripts are designed to be run from a single directory. If you've cloned/downloaded the git repo, this means you will need to add your orthomosaics and shapefile plots to the directory into a folder separately!

All parameter inputs are controlled by the [`control.txt`](https://github.com/volpatoo/HTP-via-drone-imagery/blob/master/matuRity/control.txt), which is processed directly by the [`matuRity_est.R`](https://github.com/volpatoo/HTP-via-drone-imagery/blob/master/matuRity/matuRity_est.R) file, which also loads the libraries and custom functions in [`functions_PM.R`](https://github.com/volpatoo/HTP-via-drone-imagery/blob/master/matuRity/functions_PM.R). Note that all libraries will be automatically downloaded on the first run of the script!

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
