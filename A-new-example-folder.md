[[Return to Making your own example| Making your own example]]


***

## Minor updates for naming of files, classes and linking

A new executable was created by changing references to “BinaryBH” to “ScalarField” in the example files. If you use vim as your editor (as God intended), the command to find and replace with a check and confirmation for each replacement is:

    :%s/OldWord/NewWord/gc

The updates below should result in an identical executable, but simply one with a new name. It is useful to check that the code still compiles and runs after this step. Here we describe briefly the function of each file in which naming changes were required.

### GNUmakefile

This tells the compiler where to find the included files and what the name of the executable will start with when the “make all” command is executed. Thus “ebase" was changed and “src_dirs" was updated to include the new libraries that would be needed for the problem (in this case the folder Matter and the location of the initial conditions for the scalar field were added)

    ebase := Main_ScalarField

    src_dirs := $(GRCHOMBO_SOURCE)/Matter $(GRCHOMBO_SOURCE)/InitialConditions/ScalarField etc

Note that one should have already set the location of $GRCHOMBO_SOURCE in the local .bash_rc or .profile file. 

### Main_ScalarField.cpp

This contains the main() function and the function which runs the AMR object (which controls the setup and running of the evolution on the AMR grid). We need to amend the includes to include the right Level file (see later)

    #include "ScalarFieldLevel.hpp"

And update the code for the template to the DefaultLevelFactory:

    DefaultLevelFactory<ScalarFieldLevel> scalar_field_level_fact(sim_params);
    ...
    setupAMRObject(amr, scalar_field_level_fact);

### ScalarFieldLevel

This is the file in which the key problem specific tasks are included. There is an .hpp header file and a .impl.hpp file for the detail. 

At this stage the naming was simply updated to reflect the change of BinaryBH to ScalarField in various places such as changing the class name to: 

    class ScalarFieldLevel : public GRAMRLevel
    ...
    void ScalarFieldLevel::specificAdvance()
    {
    etc

and to give the correct friend class

    friend class DefaultLevelFactory<ScalarFieldLevel>;

Other more detailed changes are discussed later. Note that one must also change the include guards: 

    #ifndef SCALARFIELDLEVEL_HPP_
    #define SCALARFIELDLEVEL_HPP_
    ...
    #endif /* SCALARFIELDLEVEL_HPP_ */

which prevent the file being included more than once by the compiler. 

You should now check that everything still compiles and runs.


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