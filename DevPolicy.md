TBW

## Python coding style

Note, that the PyTables code base is now largely PEP8 compliant.  We require that all new contributions follow this style guideline in any *.py files, and where appropriate, is recommended for *.pxd and *.pyx files.  The following are known exceptions to these rules:

* For natural naming to work, `_v_xxx`, `_g_xxx` and `_f_xxx` attributes & methods are not considered private.
* For backwards compatibility, older non-PEP8 compliant APIs may be present as long as they issue approriate deprecation warnings.
* The power operator (``x**y``) need not have whitespace surrounding it.

Please see also http://pypi.python.org/pypi/pep8, http://pypi.python.org/pypi/pyflakes, etc.  Also note that the ``tables/tests/*.py`` files may require some additional cleanup.

## reStructuresText coding style

TBW


## Git repository

The work-flow and branching/merging model described in [git-flow](http://nvie.com/posts/a-successful-git-branching-model) should be used when acting on the PyTables main repository.

See also [Omero policy](https://trac.openmicroscopy.org.uk/ome/wiki/WorkingWithOmero/UsingGit#Branches)


### Non maintenance branches

Non maintenance branches should be removed from the public repository once merged, otherwise they clutters up what others check out.
Only maintenance branches and similar need to remain visible.

To remove a branch from a remote repository:

```sh
$ git push origin :<name of branch to remove>
To git@github.com:PyTables/PyTables.git
- [deleted] <name of branch to remove>
```
