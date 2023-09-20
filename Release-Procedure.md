## Step 0. Open a Pull Request for merging release branch into master.

- Fork the project into your Github personal account.

- Set the `__version__` to the appropriate value in `tables/__init__.py`.

- Open a Pull Request. The Development Team will be aware of the release progress and can help with it.

## Step 1. Test the code, _really_

    $ python3 -m tables.tests.test_all --heavy

If possible run the tests under Linux (or Mac) and Windows. Make sure you run the tests in a clean environment with supported versions of the dependencies (most importantly [HDF5](http://hdfgroup.org/HDF5/doc/H5.intro.html) and [cython](http://cython.org)). Note that cython>=0.29.32 is required for PyTables > 3.8.0.

## Step 2. Update documentation

-  Make sure that `RELEASE-NOTES.txt` do contain notes about the most important changes.

-  Update the "Release timeline" section in `doc/source/release_notes.rst`.

-  Maybe update docs with copyright dates and something like that.

-  Update the `ANNOUNCE.txt.in`

## Step 3. Merge

Merge release branch into master and tag the merge commit in master with the version number.

## Step 4. Make, test and Upload!

-  Generate a tarball with the version to release, the MD5 checksum
    file, PDF doc and HTML doc tarballs:

        $ make dist

-   Make binary wheels. 
    Wheels are available as GHA artifacts of `releases/**` and `master` branches.
 
-   Use [twine](https://github.com/pypa/twine) to upload the distribution and wheels to PyPI
 
        $ twine check dist/*
        $ twine upload dist/*

-   (Optional) submit a PR to conda-forge: https://github.com/conda-forge/pytables-feedstock

## Step 5. Post release

-   Update the HTML manual on-line
    -  `make html`
    -  Manually copy doc/build/html/* into the pytables.github.io repo, and commit and push the latter

-   Post release commit on github:
    -   update the 'release notes'
    -   the announce file template
    -   update the `__version__` in `tables/__init__.py` file (--\> `__version__`+1.dev0)

## Announcing

Post a general announcement to:
    
- pytables-users
- pytables-dev
- Tweet about it and rejoice!

Be nice and include ANN: in the email's subject.
