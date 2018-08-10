# Python

Python3 bindings are available to interface to the xcloc library.  Unless the library path is explicitly specified then it is important to understand that Python will scrape the system's load library path, LD\_LIBRARY\_PATH, in attempt to find the xcloc shared library.  After the library is obtained a [ctypes](https://docs.python.org/3/library/ctypes.html) interface is used to directly call xcloc. 

## Getting Started

After installing xcloc and setting the LD\_LIBRARY\_PATH in one's bashrc, e.g,.

    LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/path/to/xcloc/lib

one can should now be ready to use the Python bindings.





