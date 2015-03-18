* if the IOOS environment is selected in the launcher, all applications you launch from there will have the IOOS environment.   On a linux or mac terminal window, you can activate the `ioos` environment by typing `source activate ioos` and deactivate it by typing `source deactivate`. On windows, you can open an Anaconda command prompt (in the Anaconda programs folder) and type `activate ioos` to activate the ioos environment, or type `deactivate` to deactivate. 

* If you want to always have the notebook server start in the same location, you can go to the anaconda command prompt and type `ipython profile create` to create a default ipython notebook configuration file.  You can then type `ipython locate profile default` to find out the directory where the configuration file was created.  Go to this directory and edit the file `ipython_notebook_config.py`, setting the value of `c.NotebookApp.notebook_dir`. 

On my system my line looks like this:
```
c.NotebookApp.notebook_dir = u'C:\\users\\rsignell\\documents\\github\\notebook'
```

* If you want to track your notebooks on github, you might want to set up the notebook server to create regular `.py` python versions of your notebooks (in addition to the `.ipynb` format that gets saved by default).  The instructions for this are here: http://stackoverflow.com/a/25765194/2005869