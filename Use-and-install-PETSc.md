This is a miscellaneous page of tips and advice on using and installing PETSc for use with the AH finder.

## Dial3 (E. de Jong)

I've installed PETSc on dial3 in our shared scratch space, so it should be ready to use for anyone that's on our project. For future reference, I'll just describe how you link it to Chombo and compile your example. 

1. You should add the following lines to ~/.bashrc to signal where the PETSc installation is:

```
export PETSC_DIR=/scratch/dp092/shared/pe-scripts/petsc-3.14.4
export PETSC_ARCH=x86-rome
export PETSC_INSTALL=/scratch/dp092/shared/petsc_install
```

2. You can compile Chombo with the following Make.defs.local: most important change are the explicit links to petsc, its dependencies and the mpifort library:

```
DIM           = 3
CXX           = CC
FC            = ftn
OPT           = HIGH
DEBUG         = FALSE
MPI           = TRUE
OPENMPCC      = TRUE
USE_64         = TRUE
USE_HDF        = TRUE
MPICXX         = CC
HDFINCFLAGS    = -I/opt/cray/pe/hdf5-parallel/1.12.0.2/CRAYCLANG/10.0/include
HDFLIBFLAGS    = -L/opt/cray/pe/hdf5-parallel/1.12.0.2/CRAYCLANG/10.0/lib -lhdf5 -lz
HDFMPIINCFLAGS = -I/opt/cray/pe/hdf5-parallel/1.12.0.2/CRAYCLANG/10.0/include
HDFMPILIBFLAGS = -L/opt/cray/pe/hdf5-parallel/1.12.0.2/CRAYCLANG/10.0/lib -lhdf5 -lz
USE_MT         = FALSE
cxxoptflags    = -g -O3
foptflags      = -O3 -hfp3 -h omp
XTRACXXFLAGS   = -craype-verbose -Wno-inconsistent-missing-override
syslibflags    = -L/opt/cray/pe/libsci/21.04.1.1/CRAY/9.0/x86_64/lib -lsci_cray -lmpifort -L${PETSC_INSTALL}/lib -lmetis -lparmetis -lsuperlu -lsuperlu_dist -lptscotch -lptscotcherr -lptscotcherrexit -lptscotchparmetis -lscotch -lscotcherr -lscotcherrexit -lscotchmetis -lpord -lcmumps -ldmumps -lesmumps -lmumps_common -lptesmumps -lsmumps -lzmumps -lpetsc
cxxcppflags   := ${cxxcppflags} -DUSE_AHFINDER
```

3. Finally, you can compile your example with the following Makefile (make sure you've set CHOMBO_HOME in your ~/.bashrc as usual): most important change is addition of PETSc include directory to src_dirs:

```
# -*- Mode: Makefile -*-

### This makefile produces an executable for each name in the `ebase'
###  variable using the libraries named in the `LibNames' variable.

# Included makefiles need an absolute path to the Chombo installation
# CHOMBO_HOME := Please set the CHOMBO_HOME locally (e.g. export CHOMBO_HOME=... in bash)

GRCHOMBO_SOURCE = ../../Source

ebase := Main_ScalarField

LibNames := AMRTimeDependent AMRTools BoxTools

src_dirs := $(GRCHOMBO_SOURCE)/utils \
            $(GRCHOMBO_SOURCE)/simd  \
            $(GRCHOMBO_SOURCE)/CCZ4  \
            $(GRCHOMBO_SOURCE)/Matter  \
            $(GRCHOMBO_SOURCE)/BoxUtils  \
            $(GRCHOMBO_SOURCE)/GRChomboCore  \
            $(GRCHOMBO_SOURCE)/TaggingCriteria  \
            $(GRCHOMBO_SOURCE)/AMRInterpolator  \
            $(GRCHOMBO_SOURCE)/ApparentHorizonFinder  \
            $(GRCHOMBO_SOURCE)/InitialConditions/BlackHoles \
            $(GRCHOMBO_SOURCE)/BlackHoles \
	    $(PETSC_INSTALL)/include

include $(CHOMBO_HOME)/mk/Make.test
```

