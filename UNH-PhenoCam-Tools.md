The University of New Hampshire hosts some tools for working with PhenoCam imagery in the [Tools](http://phenocam.sr.unh.edu/webcam/tools/) section of their PhenoCam website. This page describes relevant tools and their use. 

# PhenoCam Image Processor GUI
## Overview
The PhenoCam Image Processor is a MATLAB application with a Graphical User Interface. This tool is designed to allow the user to easily browse PhenoCam images, define regions of interest, and calculate a time series of  Green Chromatic Coordinate values.
 
## Installation
Note: official installation notes are available in the PhenoCamGUI_UserGuide.pdf included in any download of the application. 

### From Source
If one has access to MATLAB, the PhenoCam Image Processor MATLAB source code can be used directly. Simply add the folder containing the downloaded source code to your MATLAB path using the `path` command, and then enter `phenocamimageprocessor`. For example, if you download the source to C:\Users\username\Matlab\PhenoCamGUI, one would use the following code to run the application:
```matlab
path(path, 'C:\Users\username\Matlab\PhenoCamGUI')
phenocamimageprocessor
```
Alternatively, change directory to the folder containing the application source code, and then run the application:
```matlab
cd C:\Users\username\Matlab\PhenoCamGUI
phenocamimageprocessor
```

### Pre-compiled Version
Pre-compiled versions of the PhenoCam Image Processor are available for Windows [32](http://phenocam.sr.unh.edu/data/software/w32.zip) and [64](http://phenocam.sr.unh.edu/data/software/w64.zip) bit systems, and [MacOSX](http://phenocam.sr.unh.edu/data/software/PhenoCamGUI_maci64.zip). Simply download the correct version for your system, and extract the contents of the zipped download to an installation directory. 

Once Extracted, run the included executable (`phenocamW[32/64]_pkg.exe` in windows or `run_PhenoCamGUI_maci64.sh` for Mac) and follow the self-guided directions. Note that you will need to install the MATLAB runtime libraries as part of the installation process. 

## Use

# PhenoCam_toolkit
## Overview

## Use
