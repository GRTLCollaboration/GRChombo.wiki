Chombo and GRChombo require the following resources to run:

* hdf5 parallel and serial libraries
* intel and gcc compilers for fortran, c++, mpi
* intel mkl library (or BLAS/LAPACK libraries)
* PAPI (only if you wish to use it for profiling the code)

On a standard cluster these packages are not included by default when you login but need to be loaded with a command like:
'''
module load intel/compiler intel/mpi gcc hdf5/parallel intel/mkl
'''
(Note: you may need to run "module unload" on already loaded versions)

GRChombo has been compiled and tested with gcc-4.9 and higher and intel icc-16.0.3 and higher. For icc note that the gcc compatibility has to be set to gcc-4.9 or higher (note that this means that you will usually need *both* a suitable version of gcc loaded *and* the compatible intel compilers, since intel uses gcc in its mpi library).

GRChombo requires c++ standard 14 or higher so the compiler should be invoked with -std=c++14 (or higher).