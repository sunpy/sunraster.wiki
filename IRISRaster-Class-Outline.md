This wiki outlines a certain general plan of how and IRISRaster class should be built and some import development tasks to be tackled.

# Basic Object Outline
* As a simple example, let's consider data from a single raster file, i.e. one raster scan.  At the top level, the object, ```raster``` should contain a number of attributes, one of which should a data attribute, ```raster.data```.
* The ```raster.data``` attribute should be a dictionary-like object each entry of which contains the data for each spectral window, e.g. ```raster.data["spectral window"]```.
* ```raster.data["spectral window"]``` should be an e.g. list/array/etc-like object containing data for each scan, e.g. ```raster.data["spectral window"][i]```.
* ```raster.data["spectral window"][i]``` should be a sunpycube object which at minimum contains a data cube and wcs object.

# Important Development Tasks
## Initial Developement Tasks
* Get data from a single scan in a single spectral window into a sunpy cube.
* Plot a single spectrogram/exposure using sunpy cube's wcs, e.g. using wcsaxes
* Animate a single sunpycube of data from one scan making sure the axes are correctly labeled via the wcs object and wcsaxes.

## Longer Term Development Tasks
* Repeat above tasks for two scans.
* This will probably require slicing and indexing functionality to be developed so the exposures in different cubes can be accessed either by scan number and raster position, or simple by exposure number, or even time.
