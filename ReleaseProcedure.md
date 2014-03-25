```rst
Instructions to publish PyTables 3.x versions
=============================================

- Test the code on all the target platforms and all python versions:: 

    $ make heavycheck      # uses the default python interpreter
    $ make PYTHON=python3 heavycheck
    $ make PYTHON=python-dbg heavycheck
    $ make PYTHON=python3-dbg heavycheck

  to run the complete test suite or::

    $ make check

  for the reduced but still complete test suite.

  In alternative under python 2 the following command can be used::

    $ env PYTHONPATH=.:$PYTHONPATH python -c "import tables; tables.test('heavy')"

  or::

    $ env PYTHONPATH=.:$PYTHONPATH python tables/tests/test_all.py --heavy

  Note that with the complete test suite may take more than 2 hours to complete in 
  modern machines. For quick testing, you may want to run the light tests (i.e. 
  remove the 'heavy' parameter above).

  Usually it is sufficient to test just for latest releases of requires SW (python2_, 
  HDF5_, cython_, numpy_, numexpr_, zlib_, bzip2_, lzo_, blosc_).  
  In case of backward incompatibilities, users usually complain during the "release 
  candidate" stage.

- Make sure that ``ANNOUNCE.txt.in`` and ``RELEASE-NOTES.txt``
  do contain notes about the most important changes.

- Update the "Release timeline" section in ``doc/source/release_notes.rst``.

- Generate a tarball with the version to release, the MD5 checksum file,
  PDF doc and HTML doc tarballs:

  + $ git clone git@github.com:PyTables/PyTables.git
  + $ git checkout the_branch_to_release
  + $ make dist

- Generate binaries for Win

  + Generate binary packages for Python 2.6 and 2.7 (using MSVC 2008) with
    distutils and NSIS
  + *Test* packages in Win
  + Put the resulting .exe to the same directory than the main and
    document tarballs.

  .. note:: this step is now *optional* 

    Binary packages for windows are regularly produced by and made available
    by third party packagers like Christoph Gohlke (http://www.lfd.uci.edu/~gohlke/pythonlibs)
    and also by distributions like `Python(x,y)`_, ActiveState_ or Enthought_.

- Register the new package in PyPI

   + $ python setup.py register

- Upload the next packages to the download area

- Update the HTML manual on-line

- Tag the release on github

- Post release commit on github:

  + update the 'release notes', 
  + the announce file template
  + update the `VERSION` file (--> VERSION+1.dev)

- Announcing

  + Announce in pytables.org and github main pages
  + Send announcement to pytables-announce with CC to pytables-users
  + Wait 24 hours to give users a chance to test the new package
  + If everything goes well, execute the post-release actions
  + Do a general announcement to:

     - hdf-forum@hdfgroup.org
     - numpy-discussion@scipy.org
     - python-announce-list@python.org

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
.. _`Python(x,y)`: http://code.google.com/p/pythonxy
.. _ActiveState: http://www.activestate.com/activepython
.. _Enthought: http://www.enthought.com/products/epd.php

```