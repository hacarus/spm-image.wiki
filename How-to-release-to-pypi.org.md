# Prerequisites

* create account in [pypi.org](https://pypi.org) if you don't have
* create `~/.pypirc` to store your user name and password of pypi.org. For more detail, refer to [official document](https://docs.python.org/3/distutils/packageindex.html#pypirc).
* ask [@tksmd](https://github.com/tksmd) to add you to maintainer of this project

# Release procedures

* check [CI result](https://travis-ci.org/hacarus/spm-image) and confirm no broken build out there
* bump version in `spmimage/__init__.py` and push it to `development` branch and wait until CI test finishes
* merge `development` with `master` and add tag to the commit
* run `python setup.py clean sdist`. If no error happens, then run `python setup.py clean sdist upload`.