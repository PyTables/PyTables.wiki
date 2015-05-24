Note, that the PyTables code base is now largely PEP8 compliant.  We require that all new contributions follow this style guideline in any *.py files, and where appropriate, is recommended for *.pxd and *.pyx files.  The following are known exceptions to these rules:

* For natural naming to work, `_v_xxx`, `_g_xxx` and `_f_xxx` attributes & methods are not considered private.
* For backwards compatibility, older non-PEP8 compliant APIs may be present as long as they issue approriate deprecation warnings.
* The power operator (``x**y``) need not have whitespace surrounding it.

Please see also http://pypi.python.org/pypi/pep8, http://pypi.python.org/pypi/pyflakes, etc.

Also note that the ``tables/tests/*.py`` files may require some additional cleanup.
