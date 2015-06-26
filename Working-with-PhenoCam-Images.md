# Working with Images in Python
## Reading images
The misc submodule of the [scipy](http://www.scipy.org/) module contains useful functions for reading and writing images.

```python
from scipy import misc
```

The ```imread``` function will read most common image formats into memory as a [numpy](http://www.numpy.org/) matrix. 

```python
# Read an image
img = misc.imread('/path/to/phenocam/image.jpg')
```

## Accessing Image data

RGB PhenoCam images are composed of three bands: Red, Green, and Blue. Each band can be separately accessed from the numpy matrix. Note that the matrix may be indexed in the following fashion: [row,column,band] 

```python
# Separate each of the three image bands for further processing
red = img[:,:,0]
green = img[:,:,1]
blue = img[:,:,2]

# Extract the image's header (first 85 rows)
header = img[0:85,:,:]
```

## Masking an image
Coming soon

## Batch processing PhenoCam images
The python [PhenoCam toolkit](https://github.com/tmilliman/phenocam_toolkit/blob/master/python/phenocam_toolkit.py) contains convenient functions for batch processing PhenoCam images. 

### Finding images
Given a directory containing a subdirectory of a PhenoCam site's name, which itself contains images, the getsiteimglist() function will return a list of paths to PhenoCam images contained within the directory. 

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
Coming soon!

# Working with Images in MATLAB
Coming soon. 