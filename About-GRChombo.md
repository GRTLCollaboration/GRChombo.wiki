GRChombo is a code for doing numerical relativity simulations. This means that it solves the Einstein equation of general relativity, to give the time evolution of the metric components for given initial conditions.

GRChombo evolves the Einstein equation with the standard BSSN formalism, with an option to turn on CCZ4 constraint damping if required. It can stably and accurately evolve vacuum black hole spacetimes such as binary black hole mergers, and non-vacuum spacetimes such as those containing a scalar field. 

The current public release includes only a scalar field matter component, minimally coupled to gravity. However, it is straightforward in principle to adapt this to simulate other types of matter, provided that they can be described by fields with a value at each point on the grid, and a well defined evolution equation.

GRChombo takes full advantage of modern parallel computing techniques, being built on the [[Chombo code | https://commons.lbl.gov/display/chombo/Chombo+-+Software+for+Adaptive+Solutions+of+Partial+Differential+Equations]] for the solution of general partial differential equations. Its features include full adaptive mesh refinement (AMR) with block structured Berger-Rigoutsos grid generation which supports non-trivial "many-boxes-in-many-boxes" meshing hierarchies, and massive parallelism through the Message Passing Interface (MPI).

Further details on the code, its developers and their work can be found on our website [[www.grchombo.org|http://www.grchombo.org/]].