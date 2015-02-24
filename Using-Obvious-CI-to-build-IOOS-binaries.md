[Obvious-CI](https://github.com/pelson/Obvious-CI) is a collection of tools that help with continuous integration like [travis-ci](https://travis-ci.org/ioos/conda-recipes/builds) and [AppVeyor](https://ci.appveyor.com/project/comtbot/conda-recipes/history).

Using Obvious-CI, the single script `obvci_conda_build_dir.py` can build all binaries in the repository, ordered by their dependency.  Note that `obvci_conda_build_dir.py` reads the packages that are already on the channels and does not build if they are the same.

Here's how to get the script working on your system: 

```bash
conda config --add channels ioos -f

conda install obvious-ci

git clone https://github.com/ioos/conda-recipes.git

obvci_conda_build_dir.py ./conda-recipes ioos --channel main
```

The last command will build everything in the directory we just clone against the `ioos` channel.


TODO:  Configure binstar TOKEN for automatic upload.