One of the nice things about Anaconda is that you can easily create and switch between custom environments that contain only the python packages you need.  So installation consists of creating a custom environment called "ioos" and then installing a collection of packages from the IOOS anaconda channel into that environment.  Here's what you do:

## Step 1. Install Anaconda (skip if you've already installed)

There are basically two ways to install Anaconda.  The first is to install the full Anaconda distribution, which creates a base environment that contains a ton of packages that you may or may not need.  Since we will be building a custom environment that contains all the packages we need for IOOS work, we don't really need this.  The other option is to install miniconda, which installs a stripped down base environment, which is fine since we really don't use the base environment except for creating and manipulating our custom environments.   So installing the full Anaconda takes longer to download, takes up more room on your computer, but is slightly easier to install.  Miniconda takes less time and room on your disk, and is what we usually recommend.  But the choice is yours.

#### (Method A): Install the Full Anaconda Distribution 
Go to [Anaconda for Windows](https://www.continuum.io/downloads#_windows) and under "Python 2.7", choose the 32 or 64 bit Graphical Installer.   (Don't select the "PYTHON3.5" installers.  Note that you still can create Python 3 environments, but choosing Python 2.7 as default is recommended because several packages in the IOOS stack are not Py3k compliant yet.)

After downloading, run the install program, select "install just for me".  You will then be asked if you wish to make the Anaconda Python your default Python for Windows, adding anaconda to the path and modifying your registry settings. If you do not have any other installation that is a good option. If you want to keep multiple versions of python on your machine (e.g. ESRI-supplied python, or both 32 and 64 bit versions of Anaconda), then don't select the option to modify your path or modify your windows registry settings.

After successful install, go to "Start &rarr; All Programs" and open the Anaconda folder.  

Click on `Anaconda Command Prompt` to open an Anaconda Command Prompt Shell.

#### Method B: Install Miniconda 

Navigate to http://conda.pydata.org/miniconda.html and download the proper installer for you Windows platform (32 or 64 bits). We recommend to download the Python 2 version of Miniconda as not all packages are Python 3-compliant yet, so the IOOS environment you create below is based on Python 2. You can still create new Python 3 environments using the Python 2 verson of Miniconda, so you are not limiting yourself.

After downloading, run the install program, select "install just for me".  You will then be asked if you wish to make the Anaconda Python your default Python for Windows, adding anaconda to the path and modifying your registry settings. If you do not have any other installation that is a good option. If you want to keep multiple versions of python on your machine (e.g. ESRI-supplied python, or both 32 and 64 bit versions of Anaconda), then don't select the option to modify your path or modify your windows registry settings.

We now to need to get Anaconda2 to show up on the start menu.  Open a command prompt, cd to the Miniconda scripts directory.  For example:
```
cd C:\Users\rsignell\AppData\Local\Continuum\Miniconda2\Scripts`
```
In this directory, you can activate the base environment by typing in your command prompt:
```
activate
```
Now install these packages into the base environment by typing
```
conda install launcher
conda install console_shortcut
```


## Step 2: Create a new custom ioos environment

Open an Anaconda command prompt window and take note of what directory you are in.

Download the [environment file](https://raw.githubusercontent.com/ioos/conda-recipes/master/environment.yml) into this directory, and call it `environment.yml`.  You could do this by right-mouse clicking and saving the file, or by cut and pasting the lines into a text editor and saving.   If windows added a `.txt` onto the file, rename it to `environment.yml`.

In the Anaconda command prompt create the IOOS environment by typing:
```
conda env create environment.yml
```
And then start the launcher by typing
```
launcher
```
In the launcher, you can select your IOOS environment from the drop down menu at the top, and then install the notebook, and if you like, other applications like the IDE "spyder".

## Step 3. Test the Environment
https://github.com/ioos/conda-recipes/wiki#test
