```rst
Instructions to publish PyTables 2.x versions
=============================================

- Test the code on all the target platforms::

    $ env PYTHONPATH=.:$PYTHONPATH python -c "import tables; tables.test('heavy')"

  or::

    $ env PYTHONPATH=.:$PYTHONPATH python tables/tests/test_all.py --heavy

  Note that with the complete test suite may take more than 2 hours to complete in 
  modern machines. For quick testing, you may want to run the light tests (i.e. 
  remove the 'heavy' parameter above).

  .. check
  Usually it is sufficient to test just for latest releases of requires SW (pyhton2_, 
  HDF5_, cython_, numpy_, numexpr_, zlib_, bzip2_, lzo_, blosc_).  
  In case of backward incompatibilities, users usually complain during the "release 
  candidate" stage.

- Make sure that ``ANNOUNCE.txt.in`` and ``RELEASE-NOTES.txt``
  do contain notes about the most important changes.

- Generate a tarball with the version to release:
  + $ git clone git@github.com:PyTables/PyTables.git
  + $ git checkout the_branch_to_release
  + $ make
  + $ python setup.py sdist
  + $ export VERSION="x.y.z"    # x.y.z is the version to release
  + $ mv dist/tables-$VERSION.tar.gz ..
  + $ cd ..
  + $ tar xvfz tables-$VERSION.tar.gz
  + $ tar cvfz pytablesmanual-$VERSION-html.tar.gz tables-$VERSION/doc/html/
  + $ cp tables-$VERSION/doc/usersguide.pdf pytablesmanual-$VERSION.pdf

- Generate binaries for Win
  + Generate binary packages for Python 2.6 and 2.7 (using MSVC 2008) with
    distutils and NSIS
  + *Test* packages in Win
  + Put the resulting .exe to the same directory than the main and
    document tarballs.

- Upload the next packages to the download area

- Update the HTML manual on-line

- Tag the release on github

- Update the 'release notes' in github

- Announcing
  + Announce in pytables.org and github main pages
  + Register the new package in PyPI
  + Send announcement to pytables-announce with CC to pytables-users
  + Wait 24 hours to give the user a change to test the new package
  + If everything goes well, execute the post-release actions
  + Do a general announcement to:
     - hdf-forum@hdfgroup.org
     - numpy-discussion@scipy.org
     - python-announce@python.org

    (remember to put a ANN: prefix in the mail's subject).


.. _python2: http://www.python.org
.. _HDF5: http://hdfgroup.org/HDF5/doc/H5.intro.html
.. _cython: http://cython.org
.. _numpy: http://www.numpy.org
.. _numexpr: http://code.google.com/p/numexpr
.. _zlib: http://www.gzip.org/zlib
.. _bzip2: http://www.bzip.org
.. _lzo: http://www.oberhumer.com/opensource/lzo
.. _blosc: http://blosc.pytables.org

```