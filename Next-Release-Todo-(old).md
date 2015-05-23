Things listed here are either done or just wishes, I don't think there's anything here that is not in the issues too.

## TODO list for PyTables 3.1

* workaround for broken support of HDF5 < 1.8.12 (only with new compilers like gcc 4.8 etc) for
  long doubles.  Closed by [PR 300](https://github.com/PyTables/PyTables/issues/300).
  See also [gh-275](https://github.com/PyTables/PyTables/issues/275) and
  [gh-290](https://github.com/PyTables/PyTables/issues/290) -- **DONE**
* remove the file cache mechanism (see [PR 314](https://github.com/PyTables/PyTables/issues/314) and
  [PR 280](https://github.com/PyTables/PyTables/issues/280), see also
  [gh-130](https://github.com/PyTables/PyTables/issues/130),
  [gh-129](https://github.com/PyTables/PyTables/issues/129),
  [gh-292](https://github.com/PyTables/PyTables/issues/292), and
  [gh-216](https://github.com/PyTables/PyTables/issues/216)) -- **DONE**
* new node cache and compatibility with Python 3.4 (see 
  [PR 311](https://github.com/PyTables/PyTables/issues/311)) -- **DONE**
* update internal blosc to v.1.3.0 -- **DONE**
* Update pytables.org to point to sphinx docs, copy remaining files from wiki to public location -- **TODO** Anthony
* Step 2 of the plan to complete the transition to the new API (see also [gh-224](https://github.com/PyTables/PyTables/pull/224)) -- **DONE**

## TODO list for PyTables 3.0 (done)

The next major release of PyTables will be PyTables 3.0 and it will probably include full support to Python 3.

Here it is a tentative to do list for PyTables 3:

* remove all deprecated code (NOTE: this changes break the API):
  - is_pro - **DONE**
  - Numeric (see [gh-108](https://github.com/PyTables/PyTables/issues/108)) - **DONE**
  - numarray and nra (see [gh-107](https://github.com/PyTables/PyTables/issues/107)) - **DONE**
  - netcdf3 (see [gh-68](https://github.com/PyTables/PyTables/issues/68)) - **DONE**
  - MAX_THREADS (see [gh-147](https://github.com/PyTables/PyTables/issues/147)) - **DONE**
  - remove `__version__` form modules (see 
    [gh-112](https://github.com/PyTables/PyTables/issues/112)) - **DONE**
* start working an a good setup for 2to3 -- **DONE**
* handle str/unicode issues:
  - [gh-42](https://github.com/PyTables/PyTables/issues/42),
    [gh-64](https://github.com/PyTables/PyTables/issues/64) -- **DONE**
  - [gh-128](https://github.com/PyTables/PyTables/issues/128) -- **DONE**
  - [gh-151](https://github.com/PyTables/PyTables/issues/151) -- **POSTPONED**
* full support to unicode HDF5 object names -- **POSTPONED**
* native support for unicode attributes -- **DONE**
* (optional) open a new branch in the repo (see
  [this fork](https://github.com/avalentino/PyTables/tree/py3k)) -- **DONE**
* ensure that HDF5 files generated with Python 2 can be correctly opened with Python 3
  (and vice versa) -- **DONE**
* bump the format version (some of are no more supported) -- **DONE**
* update ptrepack to handle issues related to the new format version -- **DONE**
* ensure that all the required SW work (enough) on python3 -- **DONE**
* new PEP8 complian API ([gh-103](https://github.com/PyTables/PyTables/issues/103),
  [gh-224](https://github.com/PyTables/PyTables/issues/224)) -- **DONE**
* update docs and examples ([gh-224](https://github.com/PyTables/PyTables/issues/227),
  [gh-227](https://github.com/PyTables/PyTables/issues/227),
  [gh-228](https://github.com/PyTables/PyTables/issues/228),
  [gh-229](https://github.com/PyTables/PyTables/issues/229)) -- **DONE**
* fix numexpr related issues ([gh-117](https://github.com/PyTables/PyTables/issues/117),
  [gh-199](https://github.com/PyTables/PyTables/issues/199)) -- **DONE**
* address things that probably cannot be done but need at leas a deprecation
  ([gh-195](https://github.com/PyTables/PyTables/issues/195)) -- **POSTPONED**
* review the filenode API, probably it should be more similar to the std ```io``` API
  ([gh-191](https://github.com/PyTables/PyTables/issues/191)).
  If an API change is required then we should deprecate the current implementation in 
  PyTables 3.0  -- **DONE**
* ...