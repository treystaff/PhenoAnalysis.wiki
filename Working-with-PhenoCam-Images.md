# Working with Images in Python
## Reading images
The misc submodule of the [scipy](http://www.scipy.org/) module contains useful functions for reading and writing images.

```python
from scipy import misc
```

The ```imread``` function will read most common image formats into memory as a numpy matrix. 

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
Coming soon

# Working with Images in MATLAB
Coming soon. 