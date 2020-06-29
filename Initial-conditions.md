[[Return to Making your own example| Making your own example]]


***


### InitialConditions/ScalarFields/ScalarBubble

Initial conditions for the scalar field were written, to specify the values for phi and Pi across the grid at the start of the evolution.

Note that this class is not templated over anything, as it is only done once at the start of the simulation, and is very problem specific.

This is a good example of how to write a new set of initial conditions. It should be relatively straightforward to copy. The keys steps are:

1. Create a vars object of the appropriate type

        CCZ4Matter<ScalarField<> >::Vars<data_t> vars;

2. Work out where you are on the grid

        Coordinates<data_t> coords(current_cell, m_dx, m_params.centerSF);
        data_t x = coords.x
        etc

3. Assign the local values

        vars.phi = compute_phi(coords);
        vars.lapse = 1;
        etc

4. The header files provides a struct for input params which will be required for the initial conditions. This means they can be read in at runtime, rather than hard coded (which would mean that the code must be recompiled when they change).

        struct params_t {
            double amplitudeSF;//!< Amplitude of bump in initial SF bubble
            std::array<double, CH_SPACEDIM> centerSF;//!< Centre of perturbation in initial SF bubble
            double widthSF;//!< Width of bump in initial SF bubble
            double r_zero;//!< Position of bump relative to centre
        };

Note that there is nothing that explicitly checks that the initial conditions which are input satisfy the constraint equations (although you can of course calculate the violation on the grid and output it in checkpoints). But it is up to you to use sensible and consistent initial conditions. Usually if you do not, the code will crash after several timesteps.

***

[[Return to Making your own example| Making your own example]]