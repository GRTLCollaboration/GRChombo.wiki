Various essential NR tools are included as part of the code, including those required for a stable simulation - checking constraints, checking for Nans, removing the trace of A_{ij} at each step. 

Additional tools provided will be listed here. Currently the main tool is the routine for extracting and interpolating data during the simulation, but we expect to add other features shortly.

## Extraction routine

This extracts data at a given set of points, using 4th order (or other specified) interpolation on the AMR grid.

One can look at the BasicAMRInterpolatorTest to see how it works in principle. However, since one generally wishes to use it during a simulation, each AMRLevel object also knows about its parent GRAMR object, in which a pointer to the extractor is stored. 

Again it is probably easiest to look at an example to see how it is used.

## Apparent horizon finder (in development)

A draft version of this tool is currently located in the branch feature/ah_finder, and we expect to add it to the public code soon. Use of this branch is at your own risk!

Further details can be found at the [[Apparent horizon finder | Apparent horizon finder]] page.

## Initial condition solver (in development)

This tool is currently located in [Experimental Tools](https://github.com/GRChombo/Experimental_tools).

Further details can be found on the [[Initial Condition Solver] | [Initial Condition Solver]] wiki page.