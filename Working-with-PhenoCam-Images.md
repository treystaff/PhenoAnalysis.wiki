# Working with Images in Python
## Reading images
The [phenocam_toolkit](https://github.com/treystaff/PhenoAnalysis/wiki/UNH-PhenoCam-Tools#phenocam_toolkit) uses the [PIL](http://effbot.org/imagingbook/pil-index.htm) module for image management. PIL has a number of functions for reading, writing and manipulating images. 

```python
from PIL import Image

# Create a PIL image object
PIL_img = Image.open('/path/to/PhenoCam/image.jpg')
```

Alternatively, the misc submodule of the [scipy](http://www.scipy.org/) module contains useful functions for reading and writing images.

The ```imread``` function will directly read most common image formats into memory as a [numpy](http://www.numpy.org/) matrix. 

```python
from scipy import misc

# Read an image
img = misc.imread('/path/to/phenocam/image.jpg')
```

## Accessing Image data
RGB PhenoCam images are composed of three bands: Red, Green, and Blue. 

PIL image objects can be split into the image's constituent bands, which can then be converted into numpy arrays:
```python
import numpy as np

# Split the PIL image into three bands
PIL_red, PIL_green, PIL_blue = PIL_img.split()

# Read each PIL band as a numpy array
red = np.asarray(PIL_red)
green = np.asarray(PIL_green)
blue = np.asarray(PIL_blue)
```
If the bands are not split before being read as a numpy matrix (as with the `misc.imread()` function), each band can be separately accessed from the numpy matrix. Note that the matrix may be indexed in the following fashion: [row,column,band] 

```python
# Separate each of the three image bands for further processing
red = img[:,:,0]
green = img[:,:,1]
blue = img[:,:,2]

# Extract the image's header (first 85 rows)
header = img[0:85,:,:]
```

Note that, by default, reading images into numpy arrays will result in an array with a uint8 datatype. For most calculations, one may wish to change the datatype to float. One can change the datatype of a numpy array in the following fashion:  
```python
img = img.astype(np.float)
```

## Masking an image
Regions of Interest (ROIs) are commonly used to select areas in PhenoCam images from which to calculate common measures of greenness. Camera digital number values are averaged across the ROI to calculate averaged measures, such as GCC. 

ROIs are usually selected in the image foreground, and should incorporate primarily the vegetation type of interest. Multiple ROIs covering different areas of the image can be defined, allowing one to examine multiple greenness signals from a single site (e.g., [Richardson et al., 2009](http://www.esajournals.org/doi/abs/10.1890/08-2022.1)). This is particularly useful in situations where one is interested in tracking the greenness of two or more vegetation types with different phenological cycles. Petach et al., for example, defined separate ROIs for coniferous and deciduous vegetation present in the 'harvardbarn' site. Time series of GCC for the two ROIs showed considerable differences between the two signals (e.g., due to continuous foliage on coniferous trees) ([Petach et al., 2014](http://dash.harvard.edu/bitstream/handle/1/12748552/Richardson%20Petach.pdf?sequence=3)). To prevent mixed signals from differing vegetation types, it is therefore desirable to limit non-target vegetation in selected ROIs. 

An example of the difference between two ROIs for the ninemileprairie site is shown below:

![ninemile compare rois](http://i.imgur.com/Xn9s8Qy.png)

The use of ROIs is a valuable tool in the analysis of time series of PhenoCam images, but care must be taken in applying ROIs over long time series. Shifts in the PhenoCam's field of view due to strong winds or adjustments made during maintenance may cuase ROIS defined with previously captured imagery to no longer align with the actual area of interest. If this is the case, one may need to define ROIs for use over known time periods. 

ROIs are represented as mask images, and are easily used in Python. 

An example of a PhenoCam image is shown below: 
![kansas](http://i.imgur.com/bvPatW5.jpg)

This image's mask is shown below:
![mask](http://i.imgur.com/u4qOEkr.png)

The mask image is a binary black and white image, where white areas (True / value of 1) are areas that are being masked - usually sky and non-vegetated areas. Black areas (False / value of 0) are those areas of the image that will not be masked for further processing. 

**Note: The PhenoCam image and its mask image MUST share the same dimensions (height and width)!**

Using the mask above, the PhenoCam image would look like what is shown below:
![masked image](http://i.imgur.com/IKF5AvC.jpg)

Masking an image in python is easily accomplished using numpy's [Masked Array](http://docs.scipy.org/doc/numpy/reference/maskedarray.html)

Example:
```python
import numpy as np
from PIL import Image

# Open the PhenoCam and ROI images
img = Image.open('/path/to/PhenoCam/image.jpg')
roi = Image.open('/path/to/ROI/image.jpg')

# Load the image data and split into individual RGB bands
r,g,b = img.split()
r = np.asarray(r, dtype=float)
g = np.asarray(g, dtype=float)
b = np.asarray(b, dtype=float)

# load the ROI image data as a numpy array
roi = asarray(roi, dtype=bool)

# Create masked versions of the r/g/b bands:
r_masked = np.ma.array(r, mask = roi)
g_masked = np.ma.arary(g, mask = roi)
b_masked = np.ma.array(b, mask = roi)

# The masked bands can now be used in calculations:
mean_r_masked = r_masked.mean()
```

## Batch processing PhenoCam images
The python [PhenoCam toolkit](https://github.com/treystaff/PhenoAnalysis/wiki/UNH-PhenoCam-Tools#phenocam_toolkit) contains convenient functions for batch processing PhenoCam images. 

### Finding images
Given a directory containing extracted image archive(s) downloaded from the PhenoCam website, the [getsiteimglist()](https://github.com/treystaff/PhenoAnalysis/wiki/UNH-PhenoCam-Tools#getsiteimglistarchive_dir-sitename-startdt-enddt-getir) function will return a list of paths to PhenoCam images contained within the directory. 

```python
from phenocam_toolkit import getsiteimglist

# Define directory containing site archives
baseDirectory = '/path/to/directory/containing/phenocam/site/archives/'

# We are interested in the harvard forest site:
sitename = 'harvard'

# Get a list of filepaths for all RGB images contained in the harvard subdirectory:
files = getsiteimglist(baseDirectory, sitename)
```

One can also use getsiteimglist() to get images that fall within a certain date range.  

```python
# Now lets get all IR images that fall between 2010 and 2012.
import datetime

# Define a start time.
startTime = datetime.datetime(2010, 1, 1, 0, 0, 0)  # year, month, day, hour, minute, second

# And an end time
endTime = datetime.datetime(2012, 12, 31, 12, 0, 0)

# Get the file paths

irFiles = getsiteimglist(baseDirectory, sitename, startDT = startTime, endDT = endTime, getIR = True)
``` 

### Batch image processing
Below is an example of how one might batch process a series of images to obtain a common measure of greenness: the green chromatic coordinate. 

```python
from phenocam_toolkit import fn2datetime
import greenness  # From the PhenoAnalysis/Python/ directory

# Define a couple of lists to keep track of the results we obtain
gcc = []  # A list for green chromatic coordinate values
dates = []  # A list for the dates of the images we calculate gcc for

# Process each of the files found above.
for file in files:
  # Determine the current image's date
  filename = os.path.split(os.path.splitext(file)[0])[1] + '.jpg'
  date = fn2datetime(sitename, file)

  # Add the date to the dates list
  dates.append(date)

  # Open the current image
  img = misc.imread(file)

  # Calculate the mean GCC over the entire image, minus the header.
  meanGcc = greenness.mean_gcc(img[85:-1,:,:])

  # Add the calculated gcc value to the gcc list
  gcc.append(meanGcc)
```

For more information on how to calculate and interpret greenness, see the Greenness wiki page (coming soon).

# Working with Images in MATLAB
Coming soon. 