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

Pylenium is now usable!
