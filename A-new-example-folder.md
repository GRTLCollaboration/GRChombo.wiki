## Thinking about what files are needed, and where to put them

We started by copying the entire contents of the Example/BinaryBH folder into a new folder called Examples/ScalarField. This folder is where the files specific to your physics problem live. By default, all your new files and tools should be created here first.

One can subsequently move new files to the Source libraries if it is felt they would be of use for other examples (we will see in the sections on [[matter classes | Matter classes]] and [[initial conditions | Initial conditions]] what new library files were added for the Scalar Field (SF) example).

You should **never** modify existing Source files unless you have a very good reason to - they are likely to be used by other examples and you may break the code. However, you should also not just copy and paste classes wholesale to make a small modification - consider whether you can inherit from them instead. 

This step of thinking about what to add and what to reuse is very important. The idea is that any update to one class should flow through naturally to the classes that use it. If you copy a class so you can make a small modification to it, then you won't benefit from any updates made to the original at a later date, whereas if you inherit from it you will. Basically, the same code should never exist in two places - copy and paste is your enemy!

## Updates to classes within the Example/ScalarField folder

To put these new routines together, one must update the ScalarFieldLevel.impl.hpp file, which tells Chombo which problem specific routines to run at each stage in the evolution. Note that the overall program flow is specified in the AMR class which is a part of the Chombo code. At each stage there is a hook for users to enter physics specific routines, and it is these which are being specified in the ScalarFieldLevel class.

We also need to update the parameters and evolution variables, and add some auxiliary functions.

### ScalarFieldLevel.impl.hpp

This file tells Chombo which problem specific routines to run at each stage in the evolution. 

We updated the initial conditions to use the newly created initial condition class ScalarBubble (see [[Initial conditions | Initial conditions]]):

    BoxLoops::loop(ScalarBubble(m_p.initial_params, m_dx), m_state_new, m_state_new, FILL_GHOST_CELLS);

We updated the Constraints to use the new version including matter, before each checkpoint step. Note that we have to create instances of our potential and scalar field classes, to use as inputs.

    Potential potential(m_p.potential_params);
    ScalarFieldWithPotential scalar_field(potential);
    BoxLoops::loop(MatterConstraints<ScalarFieldWithPotential>(scalar_field, m_dx, m_p.G_Newton),
                                                        m_state_new, m_state_new, SKIP_GHOST_CELLS);

We updated the evolution step so that for a certain time chi was relaxed to satisfy the Hamiltonian Constraint, with the other variables' rhs set to zero.

    if (m_time < m_p.relaxtime)
    {
        //Calculate chi relaxation right hand side
        Potential potential(m_p.potential_params);
        ScalarFieldWithPotential scalar_field(potential);
        ChiRelaxation<ScalarFieldWithPotential> relaxation(scalar_field, m_dx, m_p.relaxspeed, m_p.G_Newton);
        SetValue set_other_values_zero(0.0, Interval(c_h11, c_Mom3));
        auto compute_pack1 = make_compute_pack(relaxation, set_other_values_zero);
        BoxLoops::loop(compute_pack1, a_soln, a_rhs, SKIP_GHOST_CELLS);
    }

After that time the full evolution with matter is performed. Note how the matter_t object ScalarFieldWithPotential must also be specified in angular brackets. We used typedef in the header file to define:

    // Typedef for scalar field
    typedef ScalarField<Potential> ScalarFieldWithPotential;

To avoid having to write ScalarField<Potential> as the template for MatterCCZ4.

    MatterCCZ4<ScalarFieldWithPotential> my_ccz4_matter(scalar_field, 
                                                m_p.ccz4_params, m_dx, m_p.sigma, m_p.formulation, m_p.G_Newton); 

Finally, we provide a new tagging function based on K and phi gradients:

    BoxLoops::loop(PhiAndKTaggingCriterion(m_dx, m_p.regrid_threshold_phi, m_p.regrid_threshold_K), 
                                                              current_state, tagging_criterion);

Note that we also added the ability to extract plot files using

void ScalarFieldLevel::specificWritePlotHeader(std::vector<int> &plot_states) const
{
    plot_states = {c_phi, c_K};
}

which can be adjusted to output specific variables.

### SimulationParameters.hpp

We added the assignment of values to the struct for the scalar field params (required for the initial conditions and the potential). Note that we also needed to include the header files Potential.hpp and ScalarBubble.hpp so that the correct form for the structs is known.

    ScalarBubble::params_t initial_params;
    Potential::params_t potential_params;

    //Fill in the Matter Parameters
    initial_params.amplitudeSF = amplitudeSF;
    initial_params.centerSF = centerSF;
    initial_params.widthSF = widthSF;
    initial_params.r_zero = r_zero;

    //Fill in the potential parameters
    potential_params.scalar_mass = scalar_mass;

### SimulationParameters.inc
### params.txt

We added in all the problem specific parameters that we wanted to read in from the params.txt file, for example, to read in the scalar field amplitude for the initial conditions. This allows us to make changes to the inputs without recompiling the code.

    double G_Newton;
    Real amplitudeSF, widthSF, r_zero, scalar_mass;
    std::array<double, CH_SPACEDIM> centerSF;
    //Relaxation params
    Real relaxtime, relaxspeed;

and within the reading of the params

    pp.load("G_Newton", G_Newton, 1.0);
    etc

The required values must also be added to params.txt.

### UserVariables.hpp

We updated the enum to include the new fields phi and Pi

    c_phi, // matter field added
    c_Pi,  //(minus) conjugate momentum

and in the namespace 

    "phi",
    "Pi",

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