The purpose of the page is to describe the standards that are expected of all code in irispy. All potential developers should read and abide by the following standards. Code which does not follow these standards closely will not be accepted.

## Submitting Code
In order to maintain a high-quality code, all code should be submitted as a pull request so that the IRISpy community can review the code and provide feedback. Pull requests will be reviewed by the community before being accepted.

## Core Requirements and Recommendations

###  Language Standard
English is the default language for all doc strings and inline commands. Variables names should also be based on English words. In addition, the standard for spelling is American English.

* Packages must be compatible with Python 3.x
* Docstrings must be present for all public classes/methods/functions. Additionally, examples or tutorials in the package documentation are strongly recommended.
* Unit tests are required for all public methods and functions.
* C extensions will be allowed only when they provide a significant performance enhancement over pure python. When C extensions are used, the python interface must meet interface guidelines, and the use of Cython is strongly recommended.
* Packages implementing many classes/functions not relevant to the component requested will not be accepted - the package should only include the required functionality and relevant extensions.
* The use of short cryptic variable names is highly discouraged!

## Coding Style/Conventions

* The code will follow the standard PEP8 [Style Guide for Python Code](http://www.python.org/dev/peps/pep-0008/). In particular, this includes using only 4 spaces for indentation, and never tabs. A pep8.py checker script is available at http://pypi.python.org/pypi/pep8.
* The “import numpy as np”, “import matplotlib as mpl”, and “import matplotlib.pyplot as plt” naming conventions should be used wherever relevant. 
* Classes should either use direct variable access, or python’s property mechanism for setting object instance variables. “get_value”/”set_value” style methods should be used only when getting and setting the values requires a computationally-expensive operation.
* Necessary physical constants should always be imported from sunpy.sun.constants and never hard-coded as [magic numbers](http://en.wikipedia.org/wiki/Magic_number_(programming)) in functions.

## Porting Code from IDL
As much IDL code for solar data analysis already exists in [SolarSoft](http://www.lmsal.com/solarsoft/), it is expected that many functions will need to be translated from IDL to Python for inclusion in IRISpy. The following describes the SunPy standards for how this should be done which should also be followed in IRISpy.

### Naming conventions
Much of the code in SolarSoft has its roots in Fortran. Fortran is restrictive programming languages in terms of variable names therefore many variable and function names are short and cryptic. The sunpy convention is to use easily understandable and more verbose names. Many python shells provide automatic code completion so the user experience is not likely to be impacted by longer names. When converting IDL code, the code should be converted to a more Pythonic style (e.g. more verbose, clearer) when applicable unless the function is very well-known and already has an intuitive name.

### Documentation
Copying the explanation (being careful to make modifications if things have changed) from the original IDL documentation, and including a reference to the original IDL function is required. While it may be informative to have the entire IDL documentation preserved in the Python code, this is discouraged.