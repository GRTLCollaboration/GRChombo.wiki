# Initial Condition Solver

Our [GRTresna](https://github.com/GRTLCollaboration/GRTresna) code should be used for solving the initial data problem in cases where there is an additional matter content. For vacuum binaries you should use the [TwoPunctures extension](https://github.com/GRTLCollaboration/TwoPunctures).

Any arbitrarily chosen data for the metric and sources in the 3+1 decomposition of the Einstein Equations will not necessarily be physical. The purpose of GRTresna is to solve the initial conditions equations in the ADM formalism to generate data that is consistent with the Hamiltonian and momentum constraints of GR. This initial data can then be used in a time evolution using numerical relativity codes like GRChombo.

See in particular [this page](https://github.com/GRTLCollaboration/GRTresna/wiki/Using-the-outputs-in-GRChombo) on using the outputs of GRTresna in GRChombo.


