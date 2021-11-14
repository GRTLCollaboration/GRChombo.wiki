Yes, we know, GRChombo is a *big* code. At first the number of files will seem overwhelming, but with time you will start to learn where to find things and the structure will make (some) sense. 

On this page we provide some hints on how to find your way around the code, but in the end you just have to dive in and learn as you go. Unless you are extremely proficient at coding and NR already, we strongly recommend working with a member of the collaboration who can guide you. See our website [[www.grchombo.org|http://www.grchombo.org/]] for details of members of the collaboration.

A useful pdf guide on this topic (with nicer pictures) from the latest GRChombo training day can be found in [[Useful resources | Useful resources]]. One can also find some guides here on C++ classes, inheritance and templating, which are used extensively in the code - some knowledge of these concepts is assumed below.

## Hierarchy of GRChombo

The code is designed to have 3 main levels in its hierarchy, as follows:

1. Specific Example related files, e.g. for BinaryBH - specific actions relevant to the BinaryBH example - key classes include BHAMR, BinaryBHLevel, SimulationParameters. Also important are the namespaces UserVariables and DiagnosticVariables in the BinaryBH examples folder and BinaryBH (the initial data).

   The functions that are specified at this level include things like setting initial data, calculating example-specific diagnostics, reading in example-specific parameters, specifying the tagging criterion.

This inherits most of the functionality from:

2. GRChombo - specific physics actions common to most   GR problems - key classes include GRAMR, GRAMRLevel, and SimulationParametersBase . See also the CCZ4UserVariables namespace (and most of the contents of the GRChombo Source folders).

   The functions that are specified at this level include things like performing the RHS calculation for CCZ4 and matter variables, calculating constraints, calculating the finite derivatives, checking for Nans, setting up and reading in the CCZ4 parameters.

This in turn inherits most of the functionality from:

3. Chombo - overall program flow relevant to any hyperbolic initial value problem with AMR - key classes: AMR, AMRLevel, ChomboParameters . (See also most of the contents of the `src/AMRTimeDependent` folder.)

   The functions that are specified at this level include things like setting up the initial AMR hierarchy and performing the AMR regridding and performing the Runge-Kutta update.

## Where to find the files

Logically, all of the files related to level 1:BinaryBH should be in the specific Example folder [Examples/BinaryBH](https://github.com/GRChombo/GRChombo/tree/main/Examples/BinaryBH). However, there are a few exceptions:

- The initial data class BinaryBH is considered sufficiently general to be included in the `Source` code of GRChombo rather than in the Example folder itself, so it is in [Source/InitialConditions/BlackHoles](https://github.com/GRChombo/GRChombo/tree/main/Examples/BinaryBH](https://github.com/GRChombo/GRChombo/tree/main/Source/InitialConditions/BlackHoles). For matter classes it is more likely that you will want to put the initial condition code in the Example folder itself, as it is more likely to be problem specific (as in [InitialScalarData](https://github.com/GRChombo/GRChombo/blob/main/Examples/ScalarField/InitialScalarData.hpp)).

- Similarly many functions related to evolving the black holes, and tracking their punctures, are generally useful enough to be in `Source. See in particular the [Source/BlackHoles folder](https://github.com/GRChombo/GRChombo/tree/main/Source/BlackHoles).

- We often include tagging criteria in the Source code as they are reusable in many examples. See the [Source/TaggingCriteria folder](https://github.com/GRChombo/GRChombo/tree/main/Source/TaggingCriteria).

Logically, all of the files related to level 2:GRChombo should be in the GRChombo/Source folder. However, there are exceptions:

- Some of the Example specific code is in here too if it is sufficiently general in use, as discussed above.
- Some functions that logically belong in Chombo are here too, as discussed below.

Logically, all of the files related to level 3:Chombo should be in the Chombo/src folder. However, there are exceptions:

- The ChomboParameters class is 

- The AMRInterpolator (see [[Extraction and integration | Extraction and integration]]) is a functionality that logically belongs to the Chombo code, but it didn't exist, so we wrote it and it lives in [GRChombo/Source/AMRInterpolator](https://github.com/GRChombo/GRChombo/tree/main/Source/AMRInterpolator).

- The BoundaryConditions code is a functionality that logically belongs to the Chombo code, but it didn't exist in the form we wanted, so we wrote our own and it lives in [GRChombo/Source/GRChomboCore/BoundaryConditions.hpp](https://github.com/GRChombo/GRChombo/blob/main/Source/GRChomboCore/BoundaryConditions.hpp).
