In cases where you want to generate multiple STLs at once, it is recommend to use the Processing algorithms provided with this plugin.

All the processing algorithms can be found in the "Processing Toolbox" under the label "STL Generator" and are further broken up into the following categories:
* Raster Processing
* Vector Processing

# Raster Processing
This category contains the following Processing algorithms:
* [STL from Raster](#stl-from-raster)

## STL from Raster
This processing algorithm is designed to take in a single raster file and use it to generate an STL file. It's functionally identical to the what the main plugin accomplishes.

# Vector Processing
This category contains the following Processing algorithms:
* [STL(s) scaled to fit print bed](#stls-scaled-to-fit-print-bed)
* [STL(s) scaled to fit total extent](#stls-scaled-to-fit-total-extent)

## STL(s) scaled to fit print bed
This processing algorithm is designed to take in one raster file and another vector file. The raster file is split up by the vector's features and the resulting raster files are each used to generate an STL file.

The resulting STL file's will be named according to the values in the field they were split by.

Each STL file is scaled so that they are neither wider nor longer than the "Bed Width" or the "Bed Length".


## STL(s) scaled to fit total extent
This processing algorithm is also designed to take in one raster file and another vector file. The raster file is split up by the vector's features and the resulting raster files are each used to generate an STL file.

The resulting STL file's will be named according to the values in the field they were split by.

Each STL file is scaled so that the total width and height of ALL of the models is neither wider nor longer than the "Bed Width" or the "Bed Length".
