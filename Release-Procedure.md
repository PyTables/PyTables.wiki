## Step 1. Test the code, _really_

    $ python -m tables.tests.test_all --heavy

If possible run the tests under both Python 2 and Python 3. Make sure you run the tests in a clean environment with supported versions of the dependencies (most importantly [HDF5](http://hdfgroup.org/HDF5/doc/H5.intro.html) and [cython](http://cython.org)).

## Step 2. Update documentation

-  Make sure that `RELEASE-NOTES.txt` do contain notes about the most important changes.

-  Update the "Release timeline" section in `doc/source/release_notes.rst`.

## Step 3. Make, test and Upload!

-  Generate a tarball with the version to release, the MD5 checksum
    file, PDF doc and HTML doc tarballs:

        $ make dist

-   use [twine](https://github.com/pypa/twine) to upload the distribution to PyPI

        $ twine upload dist/tables-vX.X.X.tar.gz

-   upload wheels to PyPI. 
    Wheel builders using CI: https://github.com/MacPython/pytables-wheels
    Use build-tags to replace sdist, wheels at PyPI: https://github.com/MacPython/wiki/wiki/Build-Tags
 
-   (Optional) submit a PR to conda-forge: https://github.com/conda-forge/pytables-feedstock

## Step 4. Post release

-   Update the HTML manual on-line
    -  `make html`
    -  Manually copy doc/build/html/* into the pytables.github.io repo, and commit and push the latter

-   Tag the release on github. Add release-notes to tag. Upload pdf and html manual to release.

-   Post release commit on github:
    -   update the 'release notes',
    -   the announce file template
    -   update the VERSION file (--\> VERSION+1-dev)

## Announcing

Post a general announcement to:
    
- pytables-\*
- hdf-forum@lists.hdfgroup.org
- numpy-discussion@scipy.org
- python-announce-list@python.org

Be nice and include ANN: in the email's subject.
