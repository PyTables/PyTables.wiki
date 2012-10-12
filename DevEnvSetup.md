## Python 3 on Linux (x86_64)

1. install the basic SW

   On Ubuntu 12.04:
   ```
   $ sudo apt-get install python3-dev python3-numpy libhdf5serial-dev libbz2-dev
   ```

   **NOTE**: in newer versions of Ubuntu and Debian the package for the HDF5 library has been renamed into  libhdf5-dev

2. install [Cython](http://www.cython.org) for Python 3
3. currently (oct. 2012) numexpr still doesn't support Python 3.
   A development version that mostly works on Python 3 can be downloaded form [here](http://code.google.com/r/avalentinoit-numexpr/source/checkout).

   E.g. if you use [pip](http://pypi.python.org/pypi/pip):

   ```
   pip install-e hg+https://code.google.com/r/avalentinoit-numexpr#rgg=numexpr
   ```

4. download the [py3k branch](https://github.com/avalentino/PyTables/tree/py3k) of PyTables:

   ```
   git clone -b py3k git@github.com:avalentino/PyTables.git

   ```
   for the ones who do not have a GitHub account:

   ```
   git clone -b py3k git://github.com/avalentino/PyTables.git
   ```

5. build PyTables:

   ```
   $ cd PyTables
   $ python3 setup.py build
   ```

   **NOTE**: the setup.py scripts also performs some transformation on the python source code using the [lib2to3](http://docs.python.org/py3k/library/2to3.html#module-lib2to3).
   Using

   ```
   # no 2ro3 conversion
   $ python3 setup.py build_ext --inplace
   ```

   as described in the [Users' Guide](http://pytables.github.com/usersguide/installation.html#pytables-package-installation), will not perform the 2to3 conversion.

6. run the test suite:

   ```
   $ cd build/lib.linux-x86_64-3.2
   $ env PYTHONPATH=. python3 tables/tests/test_all.py
   ...
   Ran 5081 tests in 43.592s

   FAILED (failures=214, errors=2903)
   ```
   **NOTE**: in this example we are assuming to work on a X86_64 GNU/Linux platform with Python 3.2.

   **NOTE**: currently (oct. 2012) still 1691 of 5081 tests fail :(. 

## Setup of the MSC compiler (64bit)

**WARNING**: this section could be outdated

Info kindly provided by Francesc:

```rst
1. Get the ISO version of VS 2008 (NOT 2010)

    http://www.microsoft.com/express/Downloads/

2. Install VC++ (other tools are not needed)

3. Get the Windows SDK 7 for windows 7:

    http://msdn.microsoft.com/en-us/windows/dd146047.aspx

4. and install it on your system

5. Then 

    Start Menu -> Microsoft Windows SDK v7.0 -> Visual Studio Registration -> Windows SDK Configuration Tool

6. Select "SDK version 7.0" in the combo box that appears and then 
   "Make Current"

7. After you can run the shortcut that is in 
   "C:\Program Files (x86)\Microsoft Visual Studio 9.0\VC\bin" and called 
   "Visual Studio x64 Win64" 

8. Points 6 and 7 can be replaced by the execution of the following .bat file 
   at prompt. The first line is not necessary if you've already made the point 6::

    rem Next line is needed just once
    call "C:\Program Files\Microsoft SDKs\Windows\v7.0\Setup\WindowsSdkVer.exe" -version: v7.0
    call "C:\Program Files (x86)\Microsoft Visual Studio 9.0\VC\bin\vcvars64.bat"
    set PATH = C:\Python27;C:\Python27\Scripts;%PATH%
    rem set QMAKESPEC = win32-msvc2008
    rem set QTDIR = C:\Qt\qt-everywhere-opensource-src-4.6.2
    rem set PATH =%QTDIR%\LIB;%QTDIR%\BIN;%PATH%
```