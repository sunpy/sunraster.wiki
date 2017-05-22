## SJI Object

## Raster Object
### Coordinates Systems
A data for a given IRIS spectral window is 3D data cube with the following dimensions: spectral, slit, raster.  Each dimension can be described by one or more coordinate systems.
#### Spectral
* X-Pixel number
* Wavelength (or any equivalent physical unit system, e.g. frequency)

#### Slit
* Y-Pixel number
* arcsec or physical equivalent

#### Raster
* Exposure number
* Time
* Raster position within raster scan


### Data Attribute
The data attribute should have the follow capabilities.
* Hold data cubes, one for data from each spectral window.
* Values in data cubes should be unit aware if possible.
* Associate one or more coordinate systems to each dimension of the data cubes.  The values of each coordinate system should be the same across spectral windows except for the spectral dimension.
* Index data via the coordinate values.
* Select 1D or 2D slices in any dimension(s).
* Select regions of interest based on boolean criteria and apply to all spectral windows simultaneously.  The exception to this is any selection based on the spectral dimension which is not common across spectral windows.