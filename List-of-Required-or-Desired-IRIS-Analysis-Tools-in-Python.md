## SJI Object
Outline required/desired functionality for an SJI object here.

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

## IRISpy Functionalities and Use Cases
### Combine an IRIS dataset with AIA/HMI
[From Tiago]

Overall, the simple (and common) action of comparing IRIS with AIA/HMI requires several things:
* Downloading appropriate AIA/HMI data. The IDL tool IRIS_getAIAdata gets an SSW cutout request and writes the data into an IRIS level 2 formatted file, to make the comparison easier.

The plan is to have such files available for ALL IRIS observations within the next few months. This means that we do not need to spend any time on translating IRIS_GetAIAdata into python. We will also have the “AIA cutout” for all IRIS OBS pre-made, so if folks want to go the AIA/HMI lev1.5 route, that is also a possibility.
* Co-aligning AIA with IRIS.
* Interpolating AIA/HMI for the position of the IRIS slit.
* Saving the AIA data into an intermediate file for quick comparison later.

Is it possible to just save the AIA into the python equivalent of IDL-save files? In other words, is it necessary to write these intermediate products into their own FITS files (which may be more work than really necessary?)?

### Combine IRIS observations with external datasets
[From Tiago]

This a more general case of Combining with AIA/HMI. It should be outside the scope of IRISpy or SunPy to align and calibrate the data from external observatories (or simulations). But there should be a mechanism to combine these with IRIS data, with many points to consider, e.g.:
* Detailed co-alignment (crucial for high-resolution telescopes)
* Should the external data be saved in an IRIS-like data file or kept on their own (but standard e.g. with a FITS header)?
* Should the two datasets be converted into the same sizes (resolution, cadence, field of view etc.) or kept in the original?

As a simplistic approach to combining datasets, what I have done is to
use IRIS level 3 files and use extended wavelength windows to represent
different sources. For example, have the following wavelength windows:
* ~200 wavelength points of Mg II k spectra from IRIS
* ~50 wavelength points of Si IV spectra from IRIS
* ~20 wavelength points of Halpha spectra from SST/CRISP
* Ca II H filter from the SST
* 2796 SJI from IRIS
* 1400 SJI form IRIS
* 304 from AIA
* 171 from AIA
* ..

Note that this example combines "spectral imaging" data with filtergram data. With modern instrumentation I think this will be quite common, in particular in the age of DKIST. However, forcing all the data into the same file means many tradeoffs because they will need to have the same (x, y, t) pixel correspondence. This is essential for performance, but means one should decide on which dataset "adjusts" to the other:
* keep common denominator cadence or interpolate one instrument in time to keep the higher cadence of another?
* Should data be upscaled/downscaled to the resolution of IRIS or vice-versa?
* Should the external data be cropped to the field of view of IRIS, or vice-versa?

Implementation Suggestions
--------------------------
Lijia's suggestions based on the [User Guide to Data Analysis](http://iris.lmsal.com/itn26/itn26.pdf)
* routines that load data and display header in p14,32,33 of ‘user guide to data analysis’, ex. d=iris_load(my file) and d->showiness
* data query from remote sever if not already implemented in SunPy
* iris_get_mg_features_lev2 mg ii line variable component fitting, ‘moment’ fitting, gaussian fitting, red-blue asymmetry analysis (p38) (**this may not yet exist in IDL**).
* rest wavelength calibration
* density calculation
* quick look tool like iris_xfiles

[From Shelbe]
Overlay of HEK data:
A nice to have feature, perhaps in movie tools, would be a hek query to pull start/stop times, descriptions and the bound box for solar events occurring in the SJICube.
https://www.lmsal.com/isolsearch