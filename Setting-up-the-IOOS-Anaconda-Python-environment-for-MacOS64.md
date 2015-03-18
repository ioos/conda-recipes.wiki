
## Installing the IOOS Anaconda Environment
One approach for running Anaconda is to go to https://store.continuum.io/cshop/anaconda/ and download the Anaconda installer for OS-X, which installs a large number of packages into a default environment.  We prefer to download just a minimal Anaconda (miniconda) and create our own environment using just the packages we need.  

NOTE:
These instructions require use of the Unix command line. You will need to run them in the "Terminal" application, which can be found in: `Applications\Utilities\Terminal.app`. It is recommended that you familiarize yourself with using the terminal on OS-X, at least a little bit. Here is one starting point: http://blog.teamtreehouse.com/introduction-to-the-mac-os-x-command-line 

### Download the latest version of miniconda

NOTE: You can also do a point and click download of the installer by going to this page:

http://conda.pydata.org/miniconda.html



```bash
url=http://repo.continuum.io/miniconda/Miniconda-latest-MacOSX-x86_64.sh
```
then
```
curl $url -o miniconda.sh
chmod +x miniconda.sh
```

### Install, add to path and update

```bash
./miniconda.sh -b
export PATH=$HOME/miniconda/bin:$PATH
conda update --yes conda
conda config --add channels defaults -f
conda install binstar
```

If miniconda will be your main python you should consider adding the line

`export PATH=$HOME/miniconda/bin:$PATH`

to your `.bash_profile` file. To do that, open `~/.bash_profile` in a text editor -- an easy one to use on the Mac is nano:

```bash
nano ~/.bash_profile
```
Add the above line to the end of that file, hit `ctrl+x` to quit (`y` to save).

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
curl -o ioos_exact_req.txt https://raw.githubusercontent.com/ioos/conda-recipes/master/00_env_requirements/ioos/ioos_req_exact_mac_osx.txt
conda create --yes -n ioos --file ioos_exact_req.txt python=2.7
source activate ioos
```

In case miniconda is not your main python, create an alias to add miniconda to the path and load the virtual environment with the command below.

```bash
export PATH=$HOME/miniconda/bin:$PATH && source activate ioos
```

### Exiting the IOOS environment
```bash
source deactivate
```

### Test the Environment
https://github.com/ioos/conda-recipes/wiki#test