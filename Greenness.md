Information about determining and interpreting the 'greenness' of PhenoCam images. More information to come soon.

# The Green Chromatic Coordinate (GCC)
## About
The Green Chromatic Coordinate is a widely used measure of greenness in PhenoCam images. GCC represents the proportion of green within an area of interest in a standard RGB PhenoCam image.

## Calculation
GCC is easily calculated:

```
GCC = Green / (Green + Red + Blue)
```

The mean GCC for a PhenoCam image can be calculated in Python as follows:

```python
from scipy import misc

# Read a PhenoCam image
img = misc.imread('/path/to/phenocam/image.jpg')

# Extract the mean red, green, and blue values from the image bands:
red = img[:,:,0].mean()
green = img[:,:,1].mean()
blue = img[:,:,2].mean()

# Calculate GCC:
img_gcc = green / (green + red + blue)
```

Alternatively, one can use the mean_gcc() function included in greenness.py:

```python
from greenness import mean_gcc  # greenness.py from PhenoAnalysis/Python/greenness.py 

# Calculate mean GCC
img_gcc = mean_gcc(img)
```
## Per90
About Per90 and its calculation. Coming soon. 

# Excess Greenness
About Excess greenness and its calculation. Coming soon. 

# NDVI
About NDVI and its calculation. Coming soon. 

# Other measures
Other measures of greenness may include the Simple Vegetation Index, EVI, VARIgreen,  etc. Details coming soon. 