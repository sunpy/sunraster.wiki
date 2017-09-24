This document outlines some projects for those getting familiar with IRISpy as a way for simultaneously learning and contributing.

1. Add ability to retrieve time_dependent response function via ```iris_tools.get_iris_response``` based on user defined time.  Then add this time dependent capability to the radiometric calibration functions.
2. Rewrite ```calculate_orbital_wavelength_calibration``` for current implementation of ```IRISSpectrograph``` which now relies on ```ndcube``` rather than ```xarray```.  Then a wrapper method must be written for ```IRISSpectrograph``` which calls this function and takes care of the necessary housekeeping.
3. Contribute to SunPy's ```imageanimator``` module used by ```NDCube.plot()```.  The ability to select the units in which the axes are displayed must be added.  See SunPy Issue 2288.
4. Improve test coverage for ```irispy.spectrograph``` and ```iris.iris_tools``` modules.
5. Write a new version of SJICube subclassed from NDCube.
6. Create method in NDCube and NDCubeSequence to manually change pointing by editing WCS object.
7. Put examples into docstrings.