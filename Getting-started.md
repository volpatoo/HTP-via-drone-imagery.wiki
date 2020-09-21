## Preparing your system

***

<p align="center">
A short philosophical preamble
</p>



Rather than turn this into a standard R package (e.g., something that contains functions and defines objects), I've opted for it to be as simple as possible. The workflow involves editing a control file and then executing R, rather than loading the package and then requiring the user to iteratively enter functions. This, I hope, will allow more folks to use it with less scripting overhead.



***

All code was developed and tested with R version 3.6.x, which are the last stable releases of R prior to version 4.0. I have not had access to a Windows machine and so none of the code has been tested on that system. In principal, everything should work as long as the instructions below are followed!



### Mac
If you're starting from zero you'll need Xcode and command line developer tools for Xcode. You can get Xcode from the App Store or you can find both [Xcode and command line tools here](https://developer.apple.com/download/more/). 

[Click here to get R 3.6.3 for macOS 10.11+.](https://cran.r-project.org/bin/macosx/R-3.6.3.nn.pkg)


### Windows
You'll need [Rtools for version 3.6.3](https://cran.r-project.org/bin/windows/Rtools/Rtools35.exe). Note that the link goes to the automatic download! 

Then you can grab R version 3.6.3[ here](https://cran.r-project.org/bin/windows/base/old/3.6.3/R-3.6.3-win.exe). Again that is a direct download link.

### Linux/HPC systems
If you're on a Linux system, I'm going to trust that you know what you're doing... :stuck_out_tongue_winking_eye:

All testing on an HPC system was done at [MSI](https://www.msi.umn.edu/), which is a Moab-Torque/PBS scheduled system that uses [environment modules](http://modules.sourceforge.net/). 

## Get the code!

The code is stored here on github and you can get it a few ways.

#### Mac/Linux(HPC) command line. 

Open a terminal, navigate to where you'd like to directory to be and enter

`git clone https://github.umn.edu/RIS-PepsiCo/drone_pkg.git` 


#### Windows command line 

[Follow instructions here.](https://www.jcchouinard.com/clone-github-repository-on-windows/)

#### All systems - Download a .zip of the repository


![dl drone](https://github.umn.edu/RIS-PepsiCo/drone_pkg/blob/master/download_git.png)



