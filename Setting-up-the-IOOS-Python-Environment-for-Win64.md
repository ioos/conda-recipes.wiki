One of the nice things about Anaconda is that you can easily create and switch between custom environments that contain only the python packages you need.  So installation consists of creating a custom environment called "ioos" and then installing a collection of packages from the IOOS anaconda channel into that environment.  Here's what you do:

###Install Anaconda (skip if you've already installed)

1.  Go to [Anaconda Python Distribution](https://store.continuum.io/cshop/anaconda/) and click the "download Anaconda" button.  You need to enter your email address.   The next step is choosing your installer.  Choose the `Windows 64-bit Python 2.7 Graphical Installer`.  (Don't click the `I WANT PYTHON3.4` button).

2. After downloading, run the install program, and choose either the "install just for me" or the "install for all users" option.  After successful install, go to "Start=>All Programs" and open the Anaconda folder.  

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
