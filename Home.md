Welcome to the pyleniumio wiki!


### Local Python Package

Once you have the `setup.py`, you can create the distribution package using

```bash
$ python setup.py sdist
```

This will create a `tar.gz` file which can be installed in any local Python project.
Place a copy of the tar file in your project and run:

```bash
$ pip install ./Package-1.0.4.tar.gz
```

Pylenium is now locally installable.

### Register Package

Register if it's your first time pushing:

```bash
# this is registering to the testing repo
$ python setup.py register -r pypitest
```

### Upload Package

Install `twine` if you don't already have it:

```bash
pip install twine
```

Upload the Package using twine:

```bash
$ twine upload -r pypitest -p <redacted> dist/*
```