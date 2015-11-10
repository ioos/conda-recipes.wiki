One of the nice things about Anaconda is that you can easily create and switch between custom environments that contain only the python packages you need.  So installation consists of creating a custom environment called "ioos" and then installing a collection of packages from the IOOS anaconda channel into that environment.  Here's what you do:

###Install Anaconda (skip if you've already installed)

1.  Go to [Anaconda for Windows](https://www.continuum.io/downloads#_windows) and under "Python 2.7", choose the 32 or 64 bit Graphical Installer.   (Don't select the "PYTHON3.5" installers.  Note that you still can create Python 3 environments, but choosing Python 2.7 as default is recommended because several packages in the IOOS stack are not Py3k compliant yet.)

2. After downloading, run the install program, and choose either the "install just for me" or the "install for all users" option.

If you want to run multiple versions of python on your computer, uncheck the boxes under "Advanced Options" when the installer gets to that step.  This prevents Anaconda from modifying your path or your windows registry information.  However, if you do want Anaconda to be your default Python leave that box checked.

After successful install, go to "Start &rarr; All Programs" and open the Anaconda folder.  

3. Click on `Anaconda Command Prompt` to open an Anaconda Command Prompt Shell.

4. Note what folder the Anaconda Command Prompt starts in.


### Create a new custom ioos environment

1. Open an Anaconda command prompt window and see what directory you are in, e.g. `c:\programs\anaconda`.

2. Download the [environment file](https://raw.githubusercontent.com/ioos/conda-recipes/master/environment.yml) into this directory, and call it `environment.yml`.  You could do this by right-mouse clicking and saving the file, or by cut and pasting the lines into a text editor and saving.

3. In the Anaconda command prompt type:
```
conda env create environment.yml
source activate IOOS
```

### Test the Environment
https://github.com/ioos/conda-recipes/wiki#test
