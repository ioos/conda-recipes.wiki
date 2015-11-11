## Installing the IOOS Anaconda Environment
One approach for running Anaconda is to go to https://store.continuum.io/cshop/anaconda/ and download the Anaconda installer\* for Linux,
which installs a large number of packages into a default environment.
We prefer to download just a minimal Anaconda (miniconda) and create our own environment using just the packages we need.

\* There is a [known bug](https://groups.google.com/a/continuum.io/forum/#!topic/anaconda/w8jewHj2T1A) in the full Anaconda distribution preventing the environment to work properly.  Until that bug is fixed we recommend option (1).

### Install Miniconda (with bash shell)
```bash
url=http://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh
wget $url -O miniconda.sh
bash miniconda.sh -b
export PATH=$HOME/miniconda/bin:$PATH
conda update --yes --all
```

### Create the IOOS environment
```bash
wget https://raw.githubusercontent.com/ioos/conda-recipes/master/environment.yml
conda env create environment.yml
source activate IOOS
```


### Exiting the IOOS environment
If you want to leave the IOOS environment and return to the default Anaconda environment, you can type
```bash
source deactivate
```

Remember to always add miniconda to the path and to activate the IOOS environment when starting a new shell session.
You can add the line below to your `.bashrc` and make the IOOS environment default,
but that is not recommended! You might have other applications that relies on the default system Python.
```bash
export PATH=$HOME/miniconda/bin:$PATH && source activate IOOS
```

### Note about the channels
When typing `conda info` you should see the default channel, from Continuum,
and the `ioos` channel that was automagically added via the `environment.yml` file.
If you don't see the default continuum channel, add it by typing:
```bash
conda config --add channels defaults --force
```

You can have mix-and-match more channels.
However, bare in mind that packages can be inconsistent with each other and you might end up with an unstable environment.
We recommend to keep the default channel + 1 other only.