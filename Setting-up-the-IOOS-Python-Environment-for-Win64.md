#Basic Installation

This installs and tests the IOOS packages in your default anaconda environment

## Download and Configure
* Download the free [Anaconda Python Distribution](https://store.continuum.io/cshop/anaconda/). If given a choice, choose the Python 2.7 version.

* Go to "Start=>All Programs" and open the Anaconda folder.  

* Click on `Anaconda Command Prompt` or `Anaconda 64 Command Prompt` if you have both 64 and 32-bit versions installed.

* Note what folder the Anaconda Command Prompt starts in.

* Download the [Windows requirements file](https://raw.githubusercontent.com/ioos/conda-recipes/master/00_env_requirements/ioos/windows64_req.txt) to this folder, calling it `windows64_req.txt`.

* Add the IOOS binstar channel by typing:
```
conda config --set show_channel_urls True
conda config --add channels ioos -f
```

* Check to make sure the `ioos` channel is the only channel listed in addition to the continuum channels.
```
conda info
```

* If you see other channels listed, like `rsignell`, remove them by typing
```
conda config --remove channels rsignell --force
```

* Install the packages:
```
conda install --file windows64_req.txt --yes
```

##Test your installation

* Go to "Start=>All Programs=>Anaconda" and open the Ipython Notebook. 

* Open [an example notebook](http://nbviewer.ipython.org/gist/rsignell-usgs/aa12c2b5e8a448bda780) and click the download button in the upper right.   

* Click on "File=>Open" in the Ipython Notebook and open this file.

* Click on "Cell=>All Output=>Clear" and then "Cell=>Run all" to see if it runs.
