# Contents

1. [Python](#Python)
2. [Singularity](#Singulariy)

# Python 

## Basic Python tutorials

* Datacamp (some basic courses are for free) [Learn R, Python & Data Science Online | DataCamp](https://www.datacamp.com/)

## Useful python packages for working with climate and geospatial data

* **xarray** - analysing netCDF files (N-labeled arrays and datasets): here is the [documentation](https://docs.xarray.dev/en/stable/index.html) and here a [tutorial](https://tutorial.xarray.dev/intro.html)
 
*  **geopandas** - handling geospatial data based on pandas format: here is the [documentation](https://geopandas.org/en/stable/index.html) and here a [tutorial](https://github.com/jorisvandenbossche/geopandas-tutorial)

*  **pandas** - all you need for tabular data

*  **dask** - parallelisation using xarray datasets: here is a (tutorial)(https://github.com/dask/dask-tutorial)
 
* **regionmask** - masking gridded data: here is the [documentation](https://regionmask.readthedocs.io/en/stable/index.html)

## Python Integrated Development Environment (IDE)

Python on Piz Daint: [Python (cscs.ch)](https://user.cscs.ch/tools/interactive/python/)

JupyterLab on Piz Daint: [JupyterLab (cscs.ch)](https://user.cscs.ch/tools/interactive/jupyterlab/)

# Singularity: 

Build a singularity container: 

1. build sandbox: 
sudo singularity build --sandbox /new.sand old.cont
2. edit the sandbox 
sudo singularity exec --writable /new.sand bash
3. create the container from the sandbox
sudo singularity build /home/user/singularity/new.cont /new.sand