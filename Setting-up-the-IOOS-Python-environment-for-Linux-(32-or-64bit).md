
## Installing the IOOS Anaconda Environment
One approach for running Anaconda is to go to https://store.continuum.io/cshop/anaconda/ and download the Anaconda installer for Linux, which installs a large number of packages into a default environment.  We prefer to download just a minimal Anaconda (miniconda) and create our own environment using just the packages we need.  

### Download the latest version of miniconda

For 64 bit:
```bash
url=http://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh
```
or for 32-bit:
```bash
url=http://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86.sh
```
then
```
wget $url -O miniconda.sh
chmod +x miniconda.sh
```

### Install, add to path and update

```bash
./miniconda.sh -b
export PATH=$HOME/miniconda/bin:$PATH
conda update --yes conda
```

If miniconda will be your main python you should consider adding the line

`export PATH=$HOME/miniconda/bin:$PATH`

 to your `.bashrc` or similar.

### Add the IOOS binstar channel to your channel list
```bash
conda config --set show_channel_urls True
conda config --add channels ioos -f
```
### Make sure that other development channels are not present
Type
```bash
conda info
```
and look at the channel URLs.  If you see channels like `rsignell` and `ocefpaf`, remove them using commands like:
```bash 
conda config --remove channels rsignell --force
```

### Create the custom IOOS environment
```bash
wget https://github.com/ioos/conda-recipes/blob/master/00_env_requirements/ioos/linux_req.txt
conda create --yes -n IOOS --file req.txt python=2.7
source activate IOOS
```

In case miniconda is not your main python, create an alias to add miniconda to the path and load the virtual environment with the command below.

```bash
export PATH=$HOME/miniconda/bin:$PATH && source activate IOOS
```

### Exiting the IOOS environment
```bash
source deactivate
```

## Test out the IOOS Notebooks
### Get the IOOS System Test notebooks
```bash
git clone https://github.com/ioos/system-test.git
```
or 
```
wget https://github.com/ioos/system-test/archive/master.zip
```
### Start the IPython Notebook server
Launch the ipython notebook server (enabling the `--script` option which saves a python version of your notebook every time you save):
```bash
ipython notebook --script
```
### Run the system-test notebooks
Navigate to some sample notebooks and try running them.  