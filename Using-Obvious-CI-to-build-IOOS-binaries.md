[Obvious-CI](https://github.com/pelson/Obvious-CI) is a collection of tools that help with continuous integration like [travis-ci](https://travis-ci.org/ioos/conda-recipes/builds) and [AppVeyor](https://ci.appveyor.com/project/comtbot/conda-recipes/history).

Using Obvious-CI, the single script `obvci_conda_build_dir.py` can build all binaries in the repository, ordered by their dependency.  Note that `obvci_conda_build_dir.py` reads the packages that are already on the channels and does not build if they are the same.

Here's how to get the script working on your system: 

```bash
conda config --add channels ioos -f

conda install obvious-ci

git clone https://github.com/ioos/conda-recipes.git

obvci_conda_build_dir.py ./conda-recipes ioos --channel main
```

The last command will build everything in the directory we just cloned against the `ioos` channel.  It is highly recommended that you remove any other channel from your conda config (e.g.: `conda config --remove channels rsignell -f`) to avoid conflicts.

If you are an IOOS binstar admin, or you are building for your own personal repository, you may want to upload the packages as you build.  The `obvci_conda_build_dir.py` script will do that for you if you set a `BINSTAR_TOKEN`:

```bash
TOKEN=$(binstar auth -n NAME-OF-YOUR-TOKEN --max-age 22896000 -c --scopes api)
export BINSTAR_TOKEN=$TOKEN
```
