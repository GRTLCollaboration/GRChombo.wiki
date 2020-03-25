# Binary Black Hole example

The initial conditions consist in a superposition of two boosted black holes. This uses an approximation for low boosts to solve the Hamiltonian constraint which is accurate up to order P^4.

See [[Running the BinaryBH example | Running the BinaryBH example]] for more details.

# Kerr BH example

This is a stationary Kerr solution for high spin black holes, based on the semi isotropic Kerr-Schild coordinates proposed by Brandt and Seidel and revised by Liu, Etienne and Shapiro (see arxiv gr-qc/1001.4077) for high spins.

The evolution seen initially is simply the gauge evolution as the solution settles into the puncture gauge.

# Scalar Field example

This example shows Choptuik's critical collapse, for a massive scalar field minimally couple to gravity.

A scalar field bubble is set up about the centre of the grid, at a moment of time symmetry. 

A relaxation routine is used to generate initial conditions for chi which roughly satisfy the Hamiltonian constraint. 

When evolved forward in time, the scalar field bubble collapses to the centre. For small amplitudes it will disperse, but for larger ones it will collapse to form a black hole.