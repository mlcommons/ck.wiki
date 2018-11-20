[![compatibility](https://github.com/ctuning/ck-guide-images/blob/master/ck-compatible.svg)](https://github.com/ctuning/ck)
[![License](https://img.shields.io/badge/License-BSD%203--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)

This repository contains a beta [Collective Knowledge](https://github.com/ctuning/ck) 
workflow to automate installation, execution and customization of SeisSol application 
from the [SC18 Student Cluster Competition Reproducibility Challenge](https://sc18.supercomputing.org/sc18-announces-selected-paper-for-next-student-cluster-competition-reproducibility-challenge)
across different platforms, environments and datasets.

Related resources:

* SeisSol paper: [Extreme scale multi-physics simulations of the tsunamigenic 2004 sumatra megathrust earthquake](https://dl.acm.org/citation.cfm?id=3126948)
* Original SeisSol application: https://github.com/SeisSol/SeisSol

* Collective Knowledge project: http://cKnowledge.org
* Collective Knowledge documentation: https://github.com/ctuning/ck/wiki
* Collective Knowledge vision: https://bit.ly/reboot-open-science
* Collective Knowledge Getting Started Guide: https://github.com/ctuning/ck/wiki/First-steps

* Related RESCUE-HPC@SC18 workshop: http://rescue-hpc.org

*Note that this is an ongoing and evolving project!*






# Workflow authors and contributors

* Grigori Fursin, dividiti/cTuning foundation
* Flavio Vella, Free University of Bozen-Bolzano
* Stephen Herbein, LLNL
* Carsten Uphoff, TUM
* Michael Bader, TUM





# Installing and customizing CK

First you need to install Collective Knowledge framework (CK) as described 
[here](https://github.com/ctuning/ck#Installation). 

If you have never used CK, we also suggest you to check this
[CK getting started guide](https://github.com/ctuning/ck/wiki/First-Steps).

Note that [CK](https://github.com/ctuning/ck/wiki) 
is a continuously evolving community project similar to Wikipedia,
so if you don't like something or something is not working, 
please do not hesitate to send your feedback
to the [public mailing list](https://groups.google.com/forum/#!forum/collective-knowledge),
open tickets in related [CK GitHub repositories](http://cKnowledge.org/shared-repos.html),
or even contribute patches, updates, new workflows and research components!

You may also want to check [CK customization](https://github.com/ctuning/ck/wiki/Customization).





# Installing this workflow

```
$ ck pull repo:ck-scc18
```

Note that since we strongly encourage reuse of shared code and data, 
CK will automatically check dependencies 
on other [CK repositories](http://cKnowledge.org/shared-repos.html) 
based on this [.ckr.json](https://github.com/ctuning/ck-scc18/blob/master/.ckr.json#L9),
and will also install them in a user environment. 
In this way, we a user can take advantage of all other CK [modules](http://cKnowledge.org/shared-modules.html),
[software detection plugins](http://cKnowledge.org/shared-soft-detection-plugins.html)
and [packages](http://cKnowledge.org/shared-packages.html) shared by the community!

You can find where CK stores all such repositories as follows:
```
$ ck find repo:ck-scc18
```

You can also update all CK components (including CK framework if you installed it from GitHub) 
at any time as follows:
```
$ ck pull all --kernel
```




# Testing SeisSol proxy application via CK

Now you can try to automatically build and run a simple 1-node 
SeisSol proxy application to understand how portable CK program workflow works:

```
ck run program:seissol-proxy
```

CK concept of [portable workflows](https://github.com/ctuning/ck/wiki/Portable-workflows) 
is to let users describe software dependencies (libraries, frameworks, data sets, models)
required to build and run their applications using semantic tags and version ranges. 
See example of such dependencies 
in this [meta.json file](https://github.com/ctuning/ck-scc18/blob/master/program/seissol-proxy/.cm/meta.json#L20) 
of the above workflow.

CK will then attempt to automatically detect all dependencies 
using [shared CK software plugins](http://cKnowledge.org/shared-soft-detection-plugins.html)
and performing an exhaustive search in system and user directories. 
Whenever multiple acceptable versions of a given dependency are found,
CK will ask you to choose which one to use. 
Based on your selection, CK will then register this version 
in the CK "local" repository  (CK scratch pad) using "env" entry. 

You can see all detected and registered dependencies as follows:

```
$ ck show env
```

You can also prune this search using semantic tags:
```
$ ck show env --tags=compiler
```

Next time you run the same workflow, CK will attempt to resolve dependencies using "env" entries
instead of searching in system and user paths. 
Furthermore, other CK workflows can also reuse the same dependencies.

The pros of such approach is that you can automatically 
adapt your workflow to any environment. 
This is particularly important for research workflows which should
be able to run on continuously evolving software and hardware.

**However the cons is that such workflows may be prepared 
with some untested dependencies and thus fail. 
In such case, the CK concept is to let the community
collaboratively improve such shared workflows and all related components
in spirit of Wikipedia and similar to any agile development in open source projects.**

For example, our LLNL colleagues noticed some unexpected behavior in the python detection
plugin and opened this [https://github.com/ctuning/ck-env/issues/85](ticket) 
which we collaboratively resolved shortly afterwords.

Furthermore, you can use [Spack](http://spack.io) and [EasyBuild](https://easybuild.readthedocs.io) 
to pre-install software dependencies on your platform. You can then force 
CK to search for software dependencies only in specific paths as follows:

```
$ ck set kernel var.soft_search_dirs="{path1 to already installed dependencies},{path2}..."
```

Finally, if required software is still not found, CK will attempt to automatically
install missing software via [CK packages](http://cKnowledge.org/shared-packages.html)
which are just wrappers with a unified API to other build tools and package managers 
including [spack](https://spack.io), [easybuild](https://easybuild.readthedocs.io/en/latest/), 
make, cmake, scons, etc.

For example, see the [meta.json](https://github.com/ctuning/ck-scc18/blob/master/package/lib-seissol-scc18-proxy/.cm/meta.json) 
of the SeisSol Proxy Library with other sub-dependencies.

If you encounter any problems during building and fix the, you can just restart 
the same workflow until it detects or rebuilds all dependencies and runs this code:
```
ck run program:seissol-proxy
```

**If you still experience troubles or don't understand something,
do not hesitate to open tickets or get in touch with the CK
community using this [public Google group](https://groups.google.com/forum/#!forum/collective-knowledge)!**




# Helping CK detect software dependencies

Sometimes CK software detection plugins can't find a given software if it's in an unusual path,
or if it simply takes too long to find it (see above issue with NFS). In such case, you
can help CK to manually detect and register a given software.

For example, you can force CK to detect and register a given python version as follows:

```
$ ck detect soft --tags=compiler,python --full_path={full path to a given python compiler}
$ ck show env --tags=compiler
```

## Intel compilers

If you do not yet have Intel compilers installed on your system, you can download them from [here](https://software.intel.com/en-us/intel-compilers).
You can then automatically detect and register them via CK as follows:

```
$ ck detect soft --tags=compiler,icc
```

Note that if Intel compiler was not automatically found, you can provide a path to Intel installation as follows:
```
$ ck detect soft --tags=compiler,icc --search-dirs={INSTALLATION_PATH}
```

If automatic detection is too slow (on NFS), use the following command:
```
$ ck detect soft --tags=compiler,icc --full_path={full path to compilervars.sh}
```

## Intel MPI library

Install Intel MPI lib following the instruction [here](https://software.seek.intel.com/performance-libraries)
or via [**apt**](https://software.intel.com/en-us/articles/installing-intel-free-libs-and-python-apt-repo)

```
1. wget https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS-2019.PUB
2. apt-key add GPG-PUB-KEY-INTEL-SW-PRODUCTS-2019.PUB

3. sudo wget https://apt.repos.intel.com/setup/intelproducts.list -O /etc/apt/sources.list.d/intelproducts.list
4. sudo sh -c 'echo deb https://apt.repos.intel.com/mpi all main > /etc/apt/sources.list.d/intel-mpi.list'
5. sudo apt-get update
6. sudo apt-get install intel-mpi

7. ck detect soft --tags=lib,mpi,intel
```

Note that if this library is installed in an unusual path, you can help CK detect it as follows:
```
7. ck detect soft --tags=lib,mpi,intel --search_dirs={INSTALLATION_PATH}
```

If automatic detection is too slow (on NFS), use the following command:
```
$ ck detect soft --tags=lib,mpi,intel --full_path={full path to mpiicc}
```

## GCC

You can detect and register different GCC versions in the CK as follows:
```
$ ck detect soft --tags=compiler,gcc
```

OpenMPI will be later automatically detected or installed when you run seissol program for the first time.

## SeisSol lib

You can also try to install SeisSol library yourself via CK (useful for debugging)
before running the workflow:

```
ck install package:lib-seissol-scc18-proxy --reuse_deps
```



# Running the workflow again

If all software dependencies were detected or installed successfully, 
they will be automatically picked up by CK when you run the same workflow again:

```
ck run program:seissol-proxy
```

Furthermore, all these environments will be now reused across all other CK workflows!


# Installing SeisSol MPI version

For example, you can now try to install full SeisSol application as follows:

```
ck install package:lib-seissol-scc18 --reuse_deps
```

You can see that CK now reuses all registered environments, and attempt to detect
or install the new ones:

```
$ ck show env
```

## Troubleshooting

If compilation fails due to incompatible GCC (we had some issues building SeisSol using GCC 7.3 on a few platforms), 
you can detect other GCC versions via CK and then use them with above workflows as follows:
```
$ ck detect soft:compiler.gcc

```

and then restart SeisSol installation;
```
ck install package:lib-seissol-scc18 --reuse_deps --rebuild
```


If required GCC is in an unusual path, you can help CK detect it by providing a search path as follows:
```
$ ck detect soft:compiler.gcc --search_dirs={path to GCC installation}
```
or
```
$ ck detect soft:compiler.gcc --full_path={full path to gcc}
```

If you still encounter problems, please feel free to get in touch with the 
[CK community](https://github.com/ctuning/ck/wiki/Contacts) and we will help you fix them. 
You feedback is very important since the whole point of CK is to continuously and collaboratively 
improve all shared research workflows and components thus gradually improving 
their stability and reproducibility across diverse platforms and environments!

# Running SeisSol MPI workflow

*We are now working with the community to automate execution of this application via mpirun - 
please join our [CK mailing list](https://groups.google.com/forum/#!forum/collective-knowledge)
to follow the news!*

In the mean time, you can try to run beta SeisSol workflow as follows:

```
$ ck run program:seissol-netcdf
```

You can also start a CK virtual environment and run the code yourself as follows:
```
$ ck virtual env --tags=lib,seissol

> cd ${CK_ENV_LIB_SEISSOL_BIN}
> ls

> echo ${CK_ENV_LIB_SEISSOL_BINARY}
> echo ${CK_ENV_LIB_SEISSOL_BINARY_FULL}
> echo ${CK_ENV_LIB_SEISSOL_MAPLE}
> echo ${CK_ENV_LIB_SEISSOL_SET}
> echo ${CK_ENV_LIB_SEISSOL_SRC}
```

# Customizing SeisSol workflow

```
$ ck run program:seissol-netcdf --env.MPI_NUM_PROCESSES=16 --env.OMP_NUM_THREADS=54
```

## SuperMUC  Phase 2

```
$ ck run program:seissol-netcdf --env.MPI_NUM_PROCESSES=<<processes>> --env.OMP_NUM_THREADS=54 --env.KMP_AFFINITY="compact,granularity=thread"
```

## Shaheen  II

```
$ ck run program:seissol-netcdf --env.MPI_NUM_PROCESSES=<<processes>> --env.OMP_NUM_THREADS=62 --env.KMP_AFFINITY="compact,granularity=thread"
```

## Cori

```
$ ck run program:seissol-netcdf --env.MPI_NUM_PROCESSES=<<processes>> --env.OMP_NUM_THREADS=65 --env.KMP_AFFINITY="proclist =[2-66],explicit,granularity=thread"
```

## Extra parameters

```
$ export XDMFWRITER_ALIGNMENT=8388608
$ export XDMFWRITER_BLOCK_SIZE=8388608
$ export SEISSOL_CHECKPOINT_ALIGNMENT=8388608
$ export SEISSOL_CHECKPOINT_DIRECT=1
$ export ASYNC_MODE=THREAD
$ export ASYNC_BUFFER_ALIGNMENT=8388608
```

or via CK

```
$ ck run program:seissol-netcdf ... --env.XDMFWRITER_ALIGNMENT=8388608 \
    --env.XDMFWRITER_BLOCK_SIZE=8388608 \
    --env.SEISSOL_CHECKPOINT_ALIGNMENT=8388608 \
    --env.SEISSOL_CHECKPOINT_DIRECT=1 \
    --env.ASYNC_MODE=THREAD \
    --env.ASYNC_BUFFER_ALIGNMENT=8388608
```

# Next steps

Adding CK modules and scripts to automatically run and validate all experiments, share results 
and generate interactive article similar to [this one](http://cKnowledge.org/rpi-crowd-tuning).

* LLNL: add installation of all SeisSol dependencies with fixed versions (!) via [spack](https://github.com/spack/spack);
* LLNL+dividiti: automate execution of SeisSol MPI via [Flux](https://github.com/flux-framework/flux-core);
* UGent: check installation of dependencies via [easybuild](https://easybuild.readthedocs.io/en/latest);
* dividiti: add public [CK scoreboard](http://cKnowledge.org/repo) to exchange results.
