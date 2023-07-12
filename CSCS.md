Here you'll find info related to CSCS and the Piz Daint cluster. 

Some useful links: 
* [CSCS Home page](https://www.cscs.ch/)
* [CSCS User Portal](https://user.cscs.ch/)
* [CSCS Service desk](https://jira.cscs.ch/plugins/servlet/desk)

# Contents

1. [using multifactor authentication](#MFA)
1. [Using Spack on CSCS](#Spack)
1. [Installing a Python environment for Jupyterhub using Spack](#Python_environment)

# MFA
using multifactor authentication

Instructions: 
https://user.cscs.ch/access/auth/mfa/

When you get a permission denied for the bash script to generate the key, issue the following: 
```
chmod 700 -R sshservice-cli/
```

To be able to add the key to the SSH agent, I first had to activate the ssh agent (not mentioned in the cscs instructions), which I did with: 

```
eval `ssh-agent -s`
```



## 3. Linking your spack environment (supporting cartopy) to JupyterLab kernel

```
module load jupyter-utils
pip install ipykernel
kernel-create -n t-cartopy-kernel
```


For more information you can check [here](https://user.cscs.ch/tools/interactive/jupyterlab/#creating-jupyter-kernels-for-python) and for questions, contact gabriel.hes@univ-tlse3.fr

# Spack
Using Spack package manager on CSCS

Spack is a package manager to compile and install packages onto CSCS. It offers the option to install and maintain packages within environments as well. 

This page contains an overview of the most usefull commands when using spack on piz daint. 

For a more information, check the [Spack page of CSCS](https://user.cscs.ch/computing/compilation/spack/) and [official spack documentation](https://spack.readthedocs.io/en/latest/). 

To add:

- Info on how to build environments

## Installation and configuration (one time set-up)

<aside>
💡 This set up has not yet been tested from a clean start, so please feel free to add additional steps. If you run into problems, contact Inne

</aside>

To install spack, clone the github repository in your $HOME, issue the setup script and load the necessary modules

```bash
git clone https://github.com/spack/spack.git
. spack/share/spack/setup-env.sh
module load daint-gpu spack-config
```

CSCS provide on PizDaint via `spack-config` module a set of spack **configurations**, i.e. a set of preset configurations allowing a spack instance to know what is already available on the system (e.g. compilers and packages, like cray-mpich).

Then, you can specify your default installation directory

```bash
cd .spack/
```

Add the following lines to the `config.yaml`  file. (create the file if it does not yet exist!)

```bash
config:
install_tree: /project/s1207/$USER/spack-install/
```

Now, all spack packages will automaticall be installed under spack-install/ in your user directory on the project folder. 

## Set-up of Spack (to do everytime when using spack)

Do this set up before using spack (necessary in every session)

```bash
. spack/share/spack/setup-env.sh
module load daint-gpu spack-config
```

## Installing a package with Spack

Let’s say we want to install ESMF using spack. 

In general, the repository of packages is maintained by the spack community, and in order to get latest updates the user have to update their spack instance by pulling last changes from the GitHub repository.

First, we check which versions of ESMF are available in spack, using `spack list esmf` or `spack info esmf`. The latter outputs the following: 

```bash
$ spack info esmf
MakefilePackage:   esmf

Description:
    The Earth System Modeling Framework (ESMF) is high-performance, flexible
    software infrastructure for building and coupling weather, climate, and
    related Earth science applications. The ESMF defines an architecture for
    composing complex, coupled modeling systems and includes data structures
    and utilities for developing individual models. The National Unified
    Operational Prediction Capability (NUOPC) Layer defines a common model
    architecture to support interoperable ESMF components. The NUOPC Layer
    is included with the ESMF package.

Homepage: https://earthsystemmodeling.org/

Preferred version:
    8.4.1       https://github.com/esmf-org/esmf/archive/refs/tags/v8.4.1.tar.gz

Safe versions:
    develop     [git] https://github.com/esmf-org/esmf.git on branch develop
    8.4.1       https://github.com/esmf-org/esmf/archive/refs/tags/v8.4.1.tar.gz
    8.3.1       https://github.com/esmf-org/esmf/archive/refs/tags/v8.3.1.tar.gz
    8.2.0       https://github.com/esmf-org/esmf/archive/refs/tags/v8.2.0.tar.gz
    8.1.1       https://github.com/esmf-org/esmf/archive/refs/tags/v8.1.1.tar.gz
    8.0.1       https://github.com/esmf-org/esmf/archive/refs/tags/v8.0.1.tar.gz

Deprecated versions:
    8.4.0       https://github.com/esmf-org/esmf/archive/refs/tags/v8.4.0.tar.gz
    8.3.0b09    [git] https://github.com/esmf-org/esmf.git at commit 5b7e546c4b
    8.3.0       https://github.com/esmf-org/esmf/archive/refs/tags/v8.3.0.tar.gz
    8.1.0       https://github.com/esmf-org/esmf/archive/refs/tags/v8.1.0.tar.gz
    8.0.0       https://github.com/esmf-org/esmf/archive/refs/tags/v8.0.0.tar.gz
    7.1.0r      https://github.com/esmf-org/esmf/archive/ESMF_7_1_0r.tar.gz

Variants:
    Name [Default]              When         Allowed values    Description
    ========================    =========    ==============    ================================================

    build_system [makefile]     --           makefile          Build systems supported by the package
    debug [off]                 --           on, off           Build with debugging symbols and options enabled
    esmf_comm [auto]            --                             Override for ESMF_COMM variable
    esmf_os [auto]              --                             Override for ESMF_OS variable
    esmf_pio [auto]             --                             Override for ESMF_PIO variable
    external-lapack [off]       --           on, off           Build with external LAPACK library
    external-parallelio [on]    [@8.3.1:]    on, off           Build with external parallelio library
    mpi [on]                    --           on, off           Build with MPI support
    netcdf [on]                 --           on, off           Build with NetCDF support
    pnetcdf [off]               --           on, off           Build with pNetCDF support
    shared [on]                 --           on, off           Build shared library
    xerces [off]                --           on, off           Build with Xerces support

Build Dependencies:
    lapack  mpi  netcdf-c  netcdf-fortran  parallel-netcdf  parallelio  xerces-c

Link Dependencies:
    lapack  mpi  netcdf-c  netcdf-fortran  parallel-netcdf  parallelio  xerces-c

Run Dependencies:
    None
```

This suggest [ESMF](https://github.com/esmf-org/esmf/releases) version 8.4.1 is the latest (and recommended!) version. We’ll install this for the gcc compiler, without parallel-netcdf

```bash
spack install esmf@8.4.1%gcc@9.3.0 ~pnetcdf
```

If all goes to plan, this will install esmf and its dependencies in the location you specified before, as the example provided below

```bash
$ [daint103:/project/s1207/ivanderk/spack-install/cray-cnl7-haswell/gcc-9.3.0]$ ls
berkeley-db-18.1.40-cpk3d6kf4dezubcydbas5fioglyje4fv
bzip2-1.0.8-nmiwlqutz6xkyf6dn4z4f7xgoev5y236
ca-certificates-mozilla-2023-01-10-bbljduw7o2mt4i3ht6phfbd373ier5ts
cmake-3.25.2-xkyqhugtn2aiz6jdk5hgijc4uporuz3l
diffutils-3.9-s67tat53jhlxis2uhh52aejaeh4xb4nn
esmf-8.4.1-eo3pwtgzowju7lb7qivljepov63hsvyt
gdbm-1.23-bxmmkihzav6xou2r2x3r3lz5mpsditmr
gmake-4.4.1-2464lxkd576e2ew4j4tn6klsfj4ncsia
hdf5-1.14.0-ckavy4bwkigwrobqrqduw4oh3b7kagby
libiconv-1.17-7f3y7vqeqjhknkyepfptoyazmeqp5zz4
libsigsegv-2.14-t7j6hc3eybli47pkw3mhani5r4obvwmc
libxml2-2.10.3-yi7edeeawbdpqd3faluzccspu3sk2cm3
m4-1.4.19-cu2oaarp5iuddbmobuc2rjzosrmwnzao
ncurses-6.4-d5axuws4r7k7pancfvseg7yppligyk3r
netcdf-c-4.9.0-tlmjuoss2bcmoyfnk3ycwzlfroeroom5
netcdf-fortran-4.6.0-yixrbitaoluai7ra737ei4wtb7rgaxwk
openssl-1.1.1t-huwrthh3ab5653m4lc63cjvakomsn3mr
parallelio-2.5.10-muq2sha6kh7ihhqbeyl7cmjjbnjdz6p4
parallel-netcdf-1.12.3-fzg3qwboncikgn5une2rjcspf4ytfaha
perl-5.36.0-sehv5nwsl5qzzt3feudc3mlngjzhaufi
readline-8.2-etn265epeirxdky3qjjqqgnfepq4355a
xz-5.4.1-dwntkgemj64bhibmxvu64jypcthr4xnh
zlib-1.2.13-fndyky5fhshqndfr7pcs6ljkvkmnlmvw
zstd-1.5.4-2c7l652ey4rcnyq5pqfsiactthp3ust3

```

Finally, you can find the ESMF Makefile inside: 

```bash
/project/s1207/ivanderk/spack-install/cray-cnl7-haswell/gcc-9.3.0/esmf-8.4.1-eo3pwtgzowju7lb7qivljepov63hsvyt/lib/esmf.m
```

Have some spa(r)ck-ling fun! ✨ 

# Python_environment

In the following steps, a python environment will be installed. This is usefull to self-install python packages (eg cartopy), for using python on daint. This can with plan python scripts or interactive with the [JupyterHub](https://jupyter.cscs.ch/). 

For the installation the Spack package manager is used. If not yet installed, follow the one-time setup described [above](#Spack). 

In this example, we will create an enviroment in which all necessary packages to analyse CTSM/CLM output will be installed. 

## 1. Creating a spack environment

load daint-{mc,gpu} and its related spack-config module
```
module load daint-mc spack-config
```
Create a folder to work in

```
mkdir env_ctsm_py
cd env_ctsm_py
```

Create a file called `spack.yaml` with the following content: 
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
The geos package is necessary for caropty to work. 

Install and activate the spack environment using the spack.yaml file (spack recognizes this file automatically). Note that the installation itself can take a couple of minutes. 

```
spack -e . concretize -f
spack -e . install
spack env activate .
```

Create the python environment and activate it
```
python -m venv env_ctsm_py
source env_ctsm_py/bin/activate
```

Install the Python packages you need using pip. Here you can add whatever modules you'll need. Below you find a list of modules that are frequently used when analysing netcdfs

```
pip install cartopy
pip install xarray
pip install geos
pip install geopandas
pip install dask
pip install regionmask
pip install scipy
pip install cf_units
```

Finally, the spack environment (supporting the python environment) will be linked to JupyterLab kernel

```
module load jupyter-utils
pip install ipykernel
kernel-create -n env_ctsm_py
```

If you get the following error `ImportError: libgeos_c.so.1: cannot open shared object file: No such file or directory` when loading cartopy while the spack environment is active, you might need to specify the geos root path in the launcher file as follows: 

```
spack location -i geos  #get the root location of geos and add it to the launcher file of the kernel
```
Once you got this information, you can customise your launcher file.
Open the launcher file of your specific kernel  `$HOME/.local/share/jupyter/kernels/kernel-name/laucher` and add
**export LD_LIBRARY_PATH=<GEOS_ROOT>/lib64:$LD_LIBRARY_PATH**
replacing <GEOS_ROOT> with the path you got from previous command

 :exclamation: **MAKE SURE TO ADD THIS VARIABLE ON TOP OF THE `launch` SCRIPT RIGHT BELOW THE *#!/usr/bin/env bash***. This will save you >3 hours.  :sweat:
