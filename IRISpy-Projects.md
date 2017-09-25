This document outlines some projects for those getting familiar with IRISpy as a way for simultaneously learning and contributing.  Projects are labeled as Easiest, Easier, Intermediate, and Harder level of difficulty and/or effort.

1. Put examples into docstrings. (Easiest)
2. Improve test coverage for ```irispy.spectrograph``` and ```iris.iris_tools``` modules.  (Easiest)
3. Add ability to retrieve time dependent response function via ```iris_tools.get_iris_response``` based on user defined time.  Then add this time dependent capability to the radiometric calibration functions.  (Easier)
4. Rewrite ```calculate_orbital_wavelength_calibration``` for current implementation of ```IRISSpectrograph``` which now relies on ```ndcube``` rather than ```xarray```.  Then a wrapper method must be written for ```IRISSpectrograph``` which calls this function and takes care of the necessary housekeeping. (Easier)
5. Create method in NDCube and NDCubeSequence to manually change pointing by editing WCS object. (Intermediate)
6. Contribute to SunPy's ```imageanimator``` module used by ```NDCube.plot()```.  The ability to select the units in which the axes are displayed must be added.  See SunPy Issue 2288. (Intermediate)
7. Write a new version of ```SJICube``` subclassed from ```NDCube```. (Harder)