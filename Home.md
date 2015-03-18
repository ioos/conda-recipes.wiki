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

