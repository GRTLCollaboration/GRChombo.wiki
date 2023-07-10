The following Google drive link (more up to date) or pdf slides detail how to use the apparent horizon finder:

* [[ AHFinder Google Slides | https://docs.google.com/presentation/d/1RkgPjCUXENbYomGCSGbEbOEXJDcQq7WMe2EdwIIT_3M/edit?usp=sharing ]] by T França
* [AHFinder PDF slides](files/MeetingApril2022/GRChombo_AHFinder.pdf "GRChombo AHFinder") by T França


The apparent horizon finder used PETSc. A page of miscellaneous tips on how to install/use this for machines we have used is given here:

[[ Use and install PETSc | Use and install PETSc]]

## Using PETSc with Mac
This was done using macOS BigSur but may work for other macOS. Official PETSc install [website](https://petsc.org/release/install/download/).

* Download PETSc from github

`git clone -b release https://gitlab.com/petsc/petsc.git petsc`

`git pull # obtain new release fixes (since a prior clone or pull)`

* Configure PETSc (from the home of PETSc installation)

`./configure --with-cc=xxx --with-cxx=xxx --with-fc=xxx --with-hdf5-dir=xxx`

for example

`./configure --with-cc=mpicc --with-cxx=mpicxx --with-fc=mpifort --with-hdf5-dir=/usr/local/Cellar/hdf5/1.12.2_2`