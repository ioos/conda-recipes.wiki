## The IOOS Python Environment
The recipes here create conda packages useful to the IOOS community.  These packages are shared with the community at [Binstar.org](http://binstar.org/ioos). 

For IOOS python users, we recommend the 
[Anaconda Scientific Python Distribution](https://store.continuum.io/cshop/anaconda/)
as the easiest way to get all the custom packages needed to run the IOOS system tests.

## Installation instructions (for Anaconda)
* Install on [Linux](https://github.com/ioos/conda-recipes/wiki/Setting-up-the-IOOS-Python-environment-for-Linux)
* Install on [Windows](https://github.com/ioos/conda-recipes/wiki/Setting-up-the-IOOS-Python-Environment-for-Win64)
* Install on [Mac OS X](https://github.com/ioos/conda-recipes/wiki/Setting-up-the-IOOS-Anaconda-Python-environment-for-MacOS64)

## Additional information on why we suggest Anaconda
Anaconda users can just `conda install`, which installs not only binary packages for their platform, but the binary libraries they depend on.  So it's easier than `pip install` and, thanks to binary relocation, more powerful than python wheels.  System-level installation of libraries and admin
privileges are not required.  Check out
[Travis Oliphant's blog piece](http://technicaldiscovery.blogspot.com/2013/12/why-i-promote-conda.html) for more info.

The recipes here are automatically built using
[Travis-CI](https://travis-ci.org/ioos/conda-recipes) with the assistance of
[Obvious-CI](https://github.com/pelson/Obvious-CI/https://github.com/ioos/conda-recipes/blob/master/.travis.yml#L14-L31).

Some bugs, like hard-coded paths, might surface when using these packages.
If you encounter one, [raise an issue](https://github.com/ioos/conda-recipes/issues).


Some bullets points:

* The numpy version is controlled by the environment variable `CONDA_NPY` (e.g.: `export CONDA_NPY=18`).
* The python version is controlled by the environment variable `CONDA_PY` (e.g.: `export CONDA_PY=27`).
* When rebuilding something with the same version we need to increment the build number in the meta.yaml.  That will ensure the installation of the new version, rather than just what is sitting around in their cache.
* To avoid the package cache we can add a -f to the install to force downloading, like: `conda install iris -f`
* There is no need for subdirs like np18py27.
* `conda build iris` will automatically build all the other dependencies (biggus, pyke, cartopy) if it finds a recipe for the requirement at the same directory level.
* That is a strong incentive to set: `conda config --set binstar_upload yes` and have all packages uploaded with one "build".