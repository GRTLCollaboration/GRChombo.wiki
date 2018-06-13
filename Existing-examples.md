# Binary Black Hole example

The initial conditions consist in a superposition of two boosted black holes. This uses an approximation (from Baumgarte and Shapiro) for low boosts which is accurate up to order P^4.

The most enlightening variable to look at in the outputs is chi, the conformal factor. When viewed on a slice through the centre of the grid, normal to the z axis, the black holes should inspiral and merge.

Note that achieving a circular trajectory is in general a hard problem in NR, and that simply setting the momentum to the Newtonian approximation will result in elliptic orbits even for well separated initial BHs. One must use the Post-Newtonian approximations, and then adjust the momentum manually over several iterations to achieve an initial eccentricity of less than 1%.

# Kerr BH example

This is a stationary Kerr solution for high spin black holes, based on the semi isotropic Kerr-Schild coordinates proposed by Brandt and Seidel and revised by Liu, Etienne and Shapiro (see arxiv gr-qc/1001.4077) for high spins.

The evolution seen initially is simply the gauge evolution as the solution settles into the puncture gauge.

# Scalar Field example

This example shows Choptuik's critical collapse, for a massive scalar field minimally couple to gravity.

A scalar field bubble is set up about the centre of the grid, at a moment of time symmetry. 

A relaxation routine is used to generate initial conditions for chi which roughly satisfy the Hamiltonian constraint. 

When evolved forward in time, the scalar field bubble collapses to the centre. For small amplitudes it will disperse, but for larger ones it will collapse to form a black hole.