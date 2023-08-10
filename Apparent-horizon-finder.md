Here we give some brief instructions on using the Apparent Horizon finder feature of the code. More detailed (but potentially out of date) instructions are given in the Further Resources section below.

## Compilation

Note that using this feature requires an update to the compilation, in particular to use [PETSc](https://petsc.org/release/overview/) libraries. 

If you are very lucky, the module file on your cluster may just work automatically, so you can simply `module load <YourPETScModule>'. You will then need to check if the `PETSC_INSTALL` and `PETSC_ARCH' environment variables are set by loading the module, which you can see by doing `module show <YourPETScModule>' or just typing `echo $PETSC_INSTALL` and seeing if anything comes up. If they are not set you need to set them explicitly, i.e. add the following to your `.bashrc':

```
export PETSC_DIR=/path/to/petsc-3.14.4
export PETSC_ARCH=x86-rome
export PETSC_INSTALL=/path/to/petsc_install
```

If you are unlucky, you may need to build [PETSc](https://petsc.org/release/overview/) yourself using the instructions on their website.  A page of miscellaneous tips on how to install/use this for machines we have used is given at [[ Use and install PETSc | Use and install PETSc]].

Now you will need to change the `Make.defs.local' file in Chombo - see the instructions [here](https://github.com/GRChombo/GRChombo/wiki/Compiling-Chombo).

The main changes are to add a link to PETSc in the `syslibflags', i.e.

```
syslibflags = -L${PETSC_INSTALL}/lib -lpetsc
```

You should also add the line:

```
cxxcppflags := ${cxxcppflags} -DUSE_AHFINDER
```

Then `make realclean` before making Chombo again as usual per the instructions [here](https://github.com/GRChombo/GRChombo/wiki/Compiling-Chombo). We wish you the best of luck.

## Updates to the Example files

The first thing to do is to add

```
$(PETSC_INSTALL)/include
```

to the list of `src_dirs` in any relevant Example `GNUmakefile`.




## Updates to params.txt

xxx

## Processing the outputs

xxx

## Further resources

The following Google drive link (more up to date) or pdf slides illustrate how to use the apparent horizon finder in more detail (thanks to Tiago França for these!)

* [[ AHFinder Google Slides | https://docs.google.com/presentation/d/1RkgPjCUXENbYomGCSGbEbOEXJDcQq7WMe2EdwIIT_3M/edit?usp=sharing ]]
* [AHFinder PDF slides](files/MeetingApril2022/GRChombo_AHFinder.pdf "GRChombo AHFinder")

