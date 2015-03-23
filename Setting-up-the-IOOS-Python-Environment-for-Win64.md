One of the nice things about Anaconda is that you can easily create and switch between custom environments that contain only the python packages you need.  So installation consists of creating a custom environment called "ioos" and then installing a collection of packages from the IOOS binstar channel into that environment.  Here's what you do:

###Install Anaconda (skip if you've already installed)

1.  Go to [Anaconda Python Distribution](https://store.continuum.io/cshop/anaconda/) and click the "download Anaconda" button.  You need to enter your email address.   The next step is choosing your installer.  Choose the `Windows 64-bit Python 2.7 Graphical Installer`.  (Don't click the `I WANT PYTHON3.4` button).

2. After downloading, run the install program, and choose either the "install just for me" or the "install for all users" option.  After successful install, go to "Start=>All Programs" and open the Anaconda folder.  

3. Click on `Anaconda Command Prompt` to open an Anaconda Command Prompt Shell.

4. Note what folder the Anaconda Command Prompt starts in.


### Create a new custom ioos environment

1. In the Anaconda Command Prompt, type "launcher" to start the Anaconda Launcher

2. In the Launcher, click on "Manage Channels" in the upper right.

8. Type "ioos" into the text box, click on "Add Channel".  You should have two channels only: `ioos` and `defaults`.  Click on "Submit". If you have additional channels, delete them.  If you don't have the `defaults` channel, add it.

1. In the Launcher, click on "Environment" at the top, then "new environment" and in the "New Environment Name" box, type "ioos" and leave the python version at 2.7.  Click on "submit".   

1. Then click on "Environment" again and make sure that "ioos" is selected. 

### Install the IOOS packages. 

1. Open an Anaconda command prompt window and see what directory you are in, e.g. `c:\programs\anaconda`.

2. Download the [Windows requirements file](https://raw.githubusercontent.com/ioos/conda-recipes/master/00_env_requirements/ioos/ioos_req_windows64.txt) into this directory, and call it `ioos_req_windows64.txt`.  You could do this by right-mouse clicking and saving the file, by cut and pasting the lines into a text editor, or if you are a windows command line fan, by starting PowerShell and typing the following command, substituting your anaconda directory in the name of the destination filename: 
```
(New-Object System.Net.WebClient).DownloadString("https://raw.githubusercontent.com/ioos/conda-recipes/master/00_env_requirements/ioos/ioos_req_windows64.txt","c:\programs\anaconda-64\ioos_req_windows64.txt")
```

3. In the Anaconda command prompt type:
```
activate ioos
conda install --file ioos_req_windows64.txt --yes
```

### Test the Environment
https://github.com/ioos/conda-recipes/wiki#test
