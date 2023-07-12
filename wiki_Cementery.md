Cementery for old wiki pages and sections which are
1. not relevant anymore
1. replaced by a better, more consistent workflow

# Cartopy - replaced by (setting up python environment on CSCS with Spack)[# Python_environment]
Using cartopy with CSCS

Cartopy python library has some requirements that has to be satisfied.
In particular:
* Python 3.8
* GEOS 3.7.2 or later ([https://trac.osgeo.org/geos/](https://trac.osgeo.org/geos/))

One solution is to use spack to build what you need for using cartopy.  

## 1. Getting spack

```
cd ~
git clone -c feature.manyFiles=true https://github.com/spack/spack.git
source ~/spack/share/spack/setup-env.sh
```

## 2. Installing cartopy


```
# load daint-{mc,gpu} and its related spack-config module
module load daint-mc spack-config

# create a folder to work in

mkdir test-cartopy && cd test-cartopy
```

Create a file you call spack.yaml file with the following content: 

```
# spack.yaml
spack:
  specs: [python, geos]
  view: true
  concretizer:
    unify: true
  modules:
    prefix_inspections:
      lib64: [LD_LIBRARY_PATH]
  packages:
    python:
      require: '@3.8:'
```


```

# create/move in this directory the spack.yaml file above
spack -e . concretize -f
spack -e . install
spack env activate .

# create the python environment with cartopy

python -m venv .virtualenv
source .virtualenv/bin/activate
pip install cartopy
python -c "import cartopy;"
```
You may need to install other important modules such as:

```
pip install geos
pip install cartopy
pip install xarray
pip install seaborn
pip install netcdf4
```
If you get the following error `ImportError: libgeos_c.so.1: cannot open shared object file: No such file or directory` when loading cartopy while the spack environment is active, you might need to specify the geos root path in the launcher file as follows: 

```
spack location -i geos  #get the root location of geos and add it to the launcher file of the kernel
```
Once you got this information, you can customise your launcher file.
Open the launcher file of your specific kernel  `$HOME/.local/share/jupyter/kernels/kernel-name/laucher` and add
**export LD_LIBRARY_PATH=<GEOS_ROOT>/lib64:$LD_LIBRARY_PATH**
replacing <GEOS_ROOT> with the path you got from previous command

## 3. Linking your spack environment (supporting cartopy) to JupyterLab kernel

```
module load jupyter-utils
pip install ipykernel
kernel-create -n t-cartopy-kernel
```

For more information you can check [here](https://user.cscs.ch/tools/interactive/jupyterlab/#creating-jupyter-kernels-for-python) and for questions, contact gabriel.hes@univ-tlse3.fr