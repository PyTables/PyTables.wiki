TBW

## Python coding style

TBW

TODO:

* exception for `_v_XXX` attributes/methods
* see also http://pypi.python.org/pypi/pep8, http://pypi.python.org/pypi/pyflakes, etc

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
