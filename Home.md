### GitBook docs
https://app.gitbook.com/@elsnoman

### Local Python Package

Once you have the `setup.py`, you can create the distribution package using `twine`.

```bash
# if you don't have twine installed yet
$ pip install twine
```

Create the source or binary (wheel) distribution:

```bash
# source
$ python setup.py sdist

# wheel
$ python setup.py bdist_wheel
```

This will create a `tar.gz` file which can be installed in any local Python project.
Place a copy of the tar file in your project and run:

```bash
$ pip install ./Package-1.0.4.tar.gz
```

### Upload Package

Upload to TestPyPi:

```bash
$ twine upload --repository-url https://test.pypi.org/legacy/ dist/*
```

Upload to PyPi

```bash
$ twine upload dist/*
```