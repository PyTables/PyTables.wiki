The next major release of PyTables will be PyTables 3.0 and it will probably include full support to Python 3.

Here it is a tentative to do list for PyTables 3:

* remove all deprecated code:

  - is_pro - **DONE**
  - Numeric (see [gh-108](https://github.com/PyTables/PyTables/issues/108)) - **DONE**
  - numarray and nra (see [gh-107](https://github.com/PyTables/PyTables/issues/107)) - **DONE**
  - netcdf3 (see [gh-68](https://github.com/PyTables/PyTables/issues/68)) - **DONE**
  - MAX_THREADS (see [gh-147](https://github.com/PyTables/PyTables/issues/147)) - **DONE**
  - remove `__version__` form modules (see [gh-112](https://github.com/PyTables/PyTables/issues/112)) - **DONE**

  **NOTE**: the above changes break the API.

* start working an a good setup for 2to3 -- **DONE**
* handle str/unicode issues (see also [gh-42](https://github.com/PyTables/PyTables/issues/42), [gh-64](https://github.com/PyTables/PyTables/issues/64), [gh-128](https://github.com/PyTables/PyTables/issues/128), [gh-151](https://github.com/PyTables/PyTables/issues/151)) -- **IN PROGRESS**
* full support to unicode HDF5 object names
* native support for unicode attributes -- **DONE**
* (optional) open a new branch in the repo (see [this fork](https://github.com/avalentino/PyTables/tree/py3k)) -- **DONE**
* ensure that HDF5 files generated with Python 2 can be correctly opened with Python 3 (and vice versa)
* bump the format version (some of are no more supported)
* update ptrepack to handle issues related to the new format version
* ensure that all the required SW work (enough) on python3 -- **DONE**
* ...
