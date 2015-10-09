
## Installing the IOOS Anaconda Environment
One approach for running Anaconda is to go to https://store.continuum.io/cshop/anaconda/ and download the Anaconda installer for Linux, which installs a large number of packages into a default environment.  We prefer to download just a minimal Anaconda (miniconda) and create our own environment using just the packages we need.  

### Install Miniconda 
```bash
url=http://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh
wget $url -O miniconda.sh
chmod +x miniconda.sh
./miniconda.sh -b
export PATH=$HOME/miniconda/bin:$PATH
conda update --yes conda
```

### Add the IOOS anaconda channel to your channel list
```bash
conda config --add channels ioos -f
```

### Make sure your channels are correct
To see what channels Anaconda will download packages from, type:
```bash
conda config --set show_channel_urls True
conda info
```
and look at the channel URLs.    You should see the default channels from Continuum and the `ioos` channel.   It should look something like this:

```bash
Current conda install:

             platform : linux-64
        conda version : 3.18.1
  conda-build version : 1.18.0
       python version : 2.7.10.final.0
     requests version : 2.7.0
     root environment : $USER/miniconda  (writable)
  default environment : $USER/miniconda
     envs directories : $USER/miniconda/envs
        package cache : $USER/miniconda/pkgs
         channel URLs : https://conda.anaconda.org/t/<TOKEN>/ioos/linux-64/
                        https://conda.anaconda.org/t/<TOKEN>/ioos/noarch/
                        https://repo.continuum.io/pkgs/free/linux-64/
                        https://repo.continuum.io/pkgs/free/noarch/
                        https://repo.continuum.io/pkgs/pro/linux-64/
                        https://repo.continuum.io/pkgs/pro/noarch/
          config file : $USER/.condarc
    is foreign system : False
```

If you don't see the default continuum channels, add them by typing: 
```bash
conda config --add channels defaults --force
```

If you see additional channels like `rsignell` and `ocefpaf`, remove them using commands like:
```bash 
conda config --remove channels rsignell --force
```

### Create the IOOS environment
```bash
wget https://raw.githubusercontent.com/ioos/conda-recipes/master/00_env_requirements/ioos/ioos_req.txt
conda create --yes -n IOOS --file ioos_req.txt python=2.7
source activate IOOS
```
### Test the IOOS Environment
https://github.com/ioos/conda-recipes/wiki#test

### Make the IOOS Environment your default
If you want this Anaconda IOOS python environment whenever you log in, add the following line to your `.bashrc` file:
```bash
export PATH=$HOME/miniconda/bin:$PATH && source activate IOOS
```

### Exiting the IOOS environment
If you want to leave the IOOS environment and return to the default Anaconda environment, you can type
```bash
source deactivate
```

