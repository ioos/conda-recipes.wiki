
## Installing the IOOS Anaconda Environment
One approach for running Anaconda is to go to https://store.continuum.io/cshop/anaconda/ and download the Anaconda installer for Linux, which installs a large number of packages into a default environment.  We prefer to download just a minimal Anaconda (miniconda) and create our own environment using just the packages we need.  

### Download the latest version of miniconda

```bash
url=http://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh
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
```
export PATH=$HOME/miniconda/bin:$PATH
```
to your `.bashrc` or similar.

### Tell conda to show channel urls
conda config --set show_channel_urls True

### Add the IOOS binstar channel to your channel list
Use this channel for NEWER systems:
```bash
conda config --add channels ioos -f
```

Use this channel for OLDER (RHEL6, for example) systems:
```bash
conda config --add channels ioos-rhel6 -f
```
If you are unsure, try the channel for newer systems, and if you get errors when you try to run the sample notebooks, try the channel for older systems.  The channel for older systems needs to be updated manually, and therefore may not always be as recent as the channel for newer systems. 

### Make sure your channels are correct
To see what channels Anaconda will download packages from, type:
```bash
conda info
```
and look at the channel URLs.    You should see only channels from Continuum and the `ioos` or `ioos-rhel6` channels.   It should look something like this:

```bash
Current conda install:
             platform : linux-64
        conda version : 3.10.1
  conda-build version : 1.8.2
       python version : 2.7.9.final.0
     requests version : 2.6.0
     root environment : /usr/local/anaconda  (read only)
  default environment : /usr/local/anaconda
     envs directories : /home/gadar/.conda/envs
                        /home/gadar/envs
                        /usr/local/anaconda/envs
        package cache : /home/gadar/.conda/envs/.pkgs
                        /home/gadar/envs/.pkgs
                        /usr/local/anaconda/pkgs
         channel URLs : https://repo.continuum.io/pkgs/free/linux-64/
                        https://repo.continuum.io/pkgs/free/noarch/
                        https://repo.continuum.io/pkgs/pro/linux-64/
                        https://repo.continuum.io/pkgs/pro/noarch/
                        https://conda.binstar.org/ioos/linux-64/
                        https://conda.binstar.org/ioos/noarch/
          config file : /home/gadar/.condarc
    is foreign system : False
```

If you don't see the continuum channels, add them by typing: 
```bash
conda config --add channels defaults --force
```

If you see additional channels like `rsignell` and `ocefpaf`, remove them using commands like:
```bash 
conda config --remove channels rsignell --force
```

### Create the custom IOOS environment
```bash
wget https://raw.githubusercontent.com/ioos/conda-recipes/master/00_env_requirements/ioos/ioos_req.txt
conda create --yes -n IOOS --file ioos_req.txt python=2.7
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

### Test the Environment
https://github.com/ioos/conda-recipes/wiki#test