#Installation

One of the nice things about Anaconda is that you can easily create and switch between custom environments that contain only the python packages you need.  So installation consists of creating a custom environment called "ioos" and then installing a collection of packages from the IOOS binstar channel into that environment.  Here's what you do:

###Install Anaconda (skip if you've already installed)

1.  Go to [Anaconda Python Distribution](https://store.continuum.io/cshop/anaconda/) and click the "download Anaconda" button.  You need to enter your email address.   The next step is choosing your installer.  Choose the `Windows 64-bit Python 2.7 Graphical Installer`.  (Don't click the `I WANT PYTHON3.4` button).

2. After downloading, run the install program, and choose either the "install just for me" or the "install for all users" option.  After successful install, go to "Start=>All Programs" and open the Anaconda folder.  

3. Click on `Anaconda Command Prompt` to open an Anaconda Command Prompt Shell.

4. Note what folder the Anaconda Command Prompt starts in.

5. Download the [Windows requirements file](https://raw.githubusercontent.com/ioos/conda-recipes/master/00_env_requirements/ioos/ioos_req_windows64.txt) to this folder, calling it `windows64_req.txt`.

### Create a new custom ioos environment

1. In the Anaconda Command Prompt, type "launcher" to start the Anaconda Launcher

2. In the Launcher, click on "Manage Channels" in the upper right.

8. Type "ioos" into the text box, click on "Add Channel" and then click on "Submit".

9. You should have two channels only: `ioos` and `defaults`.  If you have additional channels, delete them.  If you don't have the `defaults` channel, add it.

10. In the Launcher, click on "Environment" at the top, then "new environment" and in the "New Environment Name" box, type "ioos" and leave the python version at 2.7.  Click on "submit".   Then click on "Environment" again and make sure that "ioos" is selected. 

11. Install the IOOS packages.  In the Anaconda command window, type:
```
activate ioos
conda install --file ioos_req_windows64.txt --yes
```
### Test the environment
12. Grab [this example notebook](http://nbviewer.ipython.org/gist/rsignell-usgs/aa12c2b5e8a448bda780) and [this example notebook](http://nbviewer.ipython.org/gist/rsignell-usgs/bd095130fbbbd4dc3539) by opening the link, and then clicking the download button in the upper right to save the notebook to your computer.  

13. From the Launcher, make sure that the `ioos` environment is selected, and then click the `launch"`button to the right of the `ipython-notebook` app.  If you don't see the `launch` button, you need to click on `install` to install the app.

1. Once the Notebook is launched, you should see a list of directories and files, and near the top, instructions for importing a notebook.  Note that the `Ipython Notebook` has now changed it's name to `Jupyter`. 

1. Import the downloaded notebooks (I prefer to drag the downloaded notebook onto the Notebook list). 

1. In the Notebook, click on `Cell=>All Output=>Clear` to clear the existing output, and then `Cell=>Run all` to see if the output is recreated.

### Additional notes
* if the IOOS environment is selected in the launcher, all applications you launch from there will have the IOOS environment.   In the Anaconda command shell, you can activate the `ioos` environment by typing `activate ioos` and deactivate it by typing `deactivate`.

* If you want to always have the notebook server start in the same location, you can go to the anaconda command prompt and type `ipython profile create` to create a default ipython notebook configuration file.  You can then type `ipython locate profile default` to find out the directory where the configuration file was created.  Go to this directory and edit the file `ipython_notebook_config.py`, setting the value of `c.NotebookApp.notebook_dir`. 

On my system my line looks like this:
```
c.NotebookApp.notebook_dir = u'C:\\users\\rsignell\\documents\\github\\notebook'
```

* If you want to track your notebooks on github, you might want to set up the notebook server to create regular `.py` python versions of your notebooks (in addition to the `.ipynb` format that gets saved by default).  The instructions for this are here: http://stackoverflow.com/a/25765194/2005869