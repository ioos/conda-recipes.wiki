#Quick Basic Set-Up.  
This installs the IOOS packages into your default anaconda environment

1. Download the free [Anaconda Python Distribution](https://store.continuum.io/cshop/anaconda/). If given a choice, choose the Python 2.7 version.

2. Go to "Start=>All Programs" and open the Anaconda folder.  

3. Click on `Anaconda 64 Command Prompt`

4. Note what folder you are in. 

5. Download the [Windows requirements file](https://raw.githubusercontent.com/ioos/conda-recipes/master/00_env_requirements/ioos/windows64_req.txt) to this folder, calling it `windows64_req.txt`.

6. Add the IOOS binstar channel by typing:
```
conda config --set show_channel_urls True
conda config --add channels ioos -f
```

7. Check to make sure the `ioos` channel is the only channel listed in addition to the continuum channels.
```
conda info
```

8. If you see other channels listed, like `rsignell`, remove them by typing
```
conda config --remove channels rsignell --force
```

9. Install the packages:
```
conda install --file windows64_req.txt --yes
```
