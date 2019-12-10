# Common Plotting Style

* set in `./ipython_kernel_config.py` in top-level directory
* symbolic links from subdirectories to top-level file
* figures are stored in two formats
    1. SVG for online viewing
    2. PDF for export of notebooks

# Continuous Integration

Is realised by executing all notebooks using [sphinx](http://www.sphinx-doc.org) with the [nbsphinx](https://nbsphinx.readthedocs.io) extension

## Travis CI Configuration
* `./conf.py` sphinx configuration
* `./.travis.yml` configuration of travis CI environment
* `./requirements.txt` required python packages for execution of notebooks
* `./ci/requirements.txt` required python packages for CI (sphinx environment)