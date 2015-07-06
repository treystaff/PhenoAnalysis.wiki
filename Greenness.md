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

Or, using the [phenocam_toolkit's get_dn_means()](https://github.com/treystaff/PhenoAnalysis/wiki/UNH-PhenoCam-Tools#get_dn_meansim-roimask) function:
```python
from PIL import Image
from phenocam_toolkit import get_dn_means

# Open an RGB and roi image
img = Image.open('/path/to/RGB/PhenoCam/image.jpg')
roi = Image.open('/path/to/roi/image.tif')

# Obtain the mean red, green, and blue digital number values of the image within the ROI
[r_mean_roi, g_mean_roi, b_mean_roi] = get_dn_means(img,roi)

# Calculate the mean GCC value
masked_gcc = g_mean_roi / (r_mean_roi + g_mean_roi, + b_mean_roi)
```
# Per90
About Per90 and its calculation. Coming soon. 

# Excess Greenness
About Excess greenness and its calculation. Coming soon. 

# NDVI
The Normalized Difference Vegetation Index (NDVI) is a common measure of vegetation health. The NDVI is calculated using the red and near-infrared parts of the spectrum:
```
NDVI = (NIR - Red) / (NIR + Red)
```

For PhenoCams that include an 'IR View,' it is possible to create an NDVI image using the RGB and IR images with the same timestamps. 

It should be noted that the 'IR View' available through standard Stardot SC PhenoCam cameras is obtained by **removing** the IR filter from the CCD, thus exposing the camera to IR radiation that would otherwise be filtered out. The IR image is thus not a perfect comparison to other remote sensing instruments with IR sensors, as the IR image is also sensitive to the RGB portions of the spectrum.    

More soon. 

# Other measures
Other measures of greenness may include the Simple Vegetation Index, EVI, VARIgreen,  etc. Details coming soon. 