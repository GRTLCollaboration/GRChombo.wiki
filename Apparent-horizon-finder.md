The following Google drive link (more up to date) or pdf slides detail how to use the apparent horizon finder:

* [[ AHFinder Google Slides | https://docs.google.com/presentation/d/1RkgPjCUXENbYomGCSGbEbOEXJDcQq7WMe2EdwIIT_3M/edit?usp=sharing ]] by T França
* [AHFinder PDF slides](files/MeetingApril2022/GRChombo_AHFinder.pdf "GRChombo AHFinder") by T França


The apparent horizon finder used PETSc. A page of miscellaneous tips on how to install/use this for machines we have used is given here:

[[ Use and install PETSc | Use and install PETSc]]

## Using PETSc with Mac
This was done using macOS BigSur but may work for other macOS. Official PETSc install [website](https://petsc.org/release/install/download/).

Download PETSc from github

    git clone -b release https://gitlab.com/petsc/petsc.git petsc
    git pull # obtain new release fixes (since a prior clone or pull)

Configure PETSc (from the home of PETSc installation)

    ./configure --with-cc="my_c_compiler" --with-cxx="my_c++_compiler" --with-fc="my_fortran_compiler" --with-hdf5-dir="my_hdf5_path"

for example

    ./configure --with-cc=mpicc --with-cxx=mpicxx --with-fc=mpifort --with-hdf5-dir=/usr/local/Cellar/hdf5/1.12.2_2

Successful configuration should give `PETSC_DIR` and `PETSC_ARCH` paths. `PETSC_DIR` is the home directory of the PETSc repository. Set both `PETSC_DIR` and `PETSC_ARCH` as environment variables in one of `~/.bashrc`, `~/.bash_profile`, `~/.zshrc` or `~/.zsh_profile` depending which shell you use (zshell is defualt on macOS Catalina / 10.15 or newer)

Install PETSc with `make`

    make all 

or 

    make PETSC_DIR=${PETSC_DIR} PETSC_ARCH=${PETSC_ARCH} all

where the second option is only required if PETSC_DIR and PETSC_ARCH have not been set as environment variables.


Check PETSc libraries are working with 

    make check 

or 

    make PETSC_DIR=${PETSC_DIR} PETSC_ARCH=${PETSC_ARCH} check

where the second option is only required if PETSC_DIR and PETSC_ARCH have not been set as environment variables.

Change the `Make.defs.local` file in `$CHOMBO_HOME` ( = `.../Chombo/lib`). Make sure to include

* `syslibflags     = ${MPI_LINKFLAGS} -lblas -llapack -L${PETSC_DIR}/${PETSC_ARCH}/lib -lpetsc -framework Accelerate`
* `cxxcppflags    := ${cxxcppflags} -DUSE_AHFINDER`

Now compile compile Chombo in the usual way from `$CHOMBO_HOME` ( = `.../Chombo/lib`)

    make realclean
    make lib -j 8

Edit `GNUmakefile` in the desired GRChombo Example directory, it should look something like 

```
# -*- Mode: Makefile -*-

### This makefile produces an executable for each name in the `ebase'
###  variable using the libraries named in the `LibNames' variable.

# Included makefiles need an absolute path to the Chombo installation
# CHOMBO_HOME := Please set the CHOMBO_HOME locally (e.g. export CHOMBO_HOME=... in bash)

#ifndef BOOST_ROOT
#               $(error The EMDBH example requires BOOST_ROOT to be set to the root of the boost library directory.)
#endif

GRCHOMBO_SOURCE = ../../Source

ebase := Main_EMDBH

LibNames := AMRTimeDependent AMRTools BoxTools

src_dirs := $(GRCHOMBO_SOURCE)/utils \
            $(GRCHOMBO_SOURCE)/simd  \
            $(GRCHOMBO_SOURCE)/CCZ4  \
            $(GRCHOMBO_SOURCE)/Matter  \
            $(GRCHOMBO_SOURCE)/BoxUtils  \
            $(GRCHOMBO_SOURCE)/GRChomboCore  \
            $(GRCHOMBO_SOURCE)/TaggingCriteria  \
            $(GRCHOMBO_SOURCE)/AMRInterpolator  \
            $(GRCHOMBO_SOURCE)/InitialConditions/EMDBH  \
            $(GRCHOMBO_SOURCE)/InitialConditions/EMDBH/1D_SOL \
            $(GRCHOMBO_SOURCE)/Stars \
            $(GRCHOMBO_SOURCE)/BlackHoles \
            $(GRCHOMBO_SOURCE)/ApparentHorizonFinder \
            $(PETSC_DIR)/include \
            ${PETSC_DIR}/${PETSC_ARCH}/include

include $(CHOMBO_HOME)/mk/Make.test
```

Make GRChombo the usual way (again using the `make realclean` option before `make all`).