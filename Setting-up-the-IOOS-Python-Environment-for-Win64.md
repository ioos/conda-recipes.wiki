#Installation

One of the nice things about Anaconda is that you can easily create and switch between custom environments that contain only the python packages you need.  So installation consists of creating a custom environment called "ioos" and then installing a collection of packages from the IOOS binstar channel into that environment.  Here's what you do:

* __Install Anaconda__: Go to [Anaconda Python Distribution](https://store.continuum.io/cshop/anaconda/) and click the "download Anaconda" button.  You need to enter your email address.   The next step is choosing your installer.  Choose the `Windows 64-bit Python 2.7 Graphical Installer`.  (Don't click the `I WANT PYTHON3.4` button).

* After downloading, run the install program, and choose either the "install just for me" or the "install for all users" option.  After successful install, go to "Start=>All Programs" and open the Anaconda folder.  

* Click on `Anaconda Command Prompt` to open an Anaconda Command Prompt Shell.

* Note what folder the Anaconda Command Prompt starts in.

* Download the [Windows requirements file](https://raw.githubusercontent.com/ioos/conda-recipes/master/00_env_requirements/ioos/ioos_req_windows64.txt) to this folder, calling it `windows64_req.txt`.

* In the Anaconda Command Prompt, type "launcher" to start the Anaconda Launcher

* In the Launcher, click on "Manage Channels" in the upper right.

* Type "ioos" into the text box, click on "Add Channel" and then click on "Submit".

* You should have two channels only: `ioos` and `defaults`.  If you have additional channels, delete them.  If you don't have the `defaults` channel, add it.

* In the Launcher, click on "Environment" at the top, then "new environment" and in the "New Environment Name" box, type "ioos" and leave the python version at 2.7.  Click on "submit".   Then click on "Environment" again and make sure that "ioos" is selected. 

* Install the IOOS packages.  In the Anaconda command window, type:
```
activate ioos
conda install --file ioos_req_windows64.txt --yes
```

##Test your installation

* Grab [this example notebook](http://nbviewer.ipython.org/gist/rsignell-usgs/aa12c2b5e8a448bda780) by opening the link, and then clicking the download button in the upper right to save the notebook to your computer.  

* From the Launcher, make sure that the ioos environment is selected, and then click the "launch" button next to the Ipython Notebook.  If you don't see the "launch" button, you need to click on "install" to install the app.

* Once the IPython Notebook is launched, you should see a list of directories and files, and near the top, instructions for importing a notebook.

* Import the downloaded notebook (I prefer to drag the downloaded notebook onto the IPython Notebook list). 

* In the IPython Notebook, click on "Cell=>All Output=>Clear" to clear the existing output, and then "Cell=>Run all" to see if the output is recreated.

* Note: if the IOOS environment is selected in the launcher, all applications you launch from there will have the IOOS environment.   In the Anaconda command shell, you can activate the IOOS environment by typing `activate ioos` and deactivate it by typing `deactivate`.
