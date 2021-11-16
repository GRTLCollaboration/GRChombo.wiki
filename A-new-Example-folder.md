This page describes how to start marking a new example in GRChombo. You should have read [[Structure of the code| Structure of the code (aka where is everything?)]] before trying what follows.

The first thing to do is to make a new Example folder in "Examples" for any case where the compiled code will differ from an existing Example (ie, not just a change in the parameters, but a change in the actual compiled code). Normally you would start by duplicating the Example folder that is most similar to what you plan to do.

As an example, we describe here the process of copying the KerrBH example to make the ScalarField example. This was quite a major change as it added a whole new matter class - often the changes required will be far fewer.

We start by copying the entire contents of the Example/KerrBH folder into a new folder called Examples/ScalarField. This folder is where the files specific to your physics problem live. At this point you probably want to "git commit" the new folder, even though you have not changed anything yet. This will allow you to see exactly what changes you make in subsequent commits to the working Example. In this way you can track which changes break it.

We would suggest that all your new files and tools should be created in this new Example folder first. One can subsequently move the new files to the Source libraries if it is felt they would be of use for other examples (we will see in the sections on [[Additions to Source code | Additions to Source code]] what new library files were added for the Scalar Field (SF) example). But at first it is usually easier to have everything in one place.

## Step 1: Minor updates for naming of files, classes and linking

A new executable is created by changing references to “KerrBH” to “ScalarField” in all the example files. If you use vim as your editor (as God intended), the command to find and replace with a check and confirmation for each replacement is:

    :%s/OldWord/NewWord/gc

The updates below should result in an identical executable, but simply one with a new name. It is useful to check that the code still compiles and runs after this step. Here we describe briefly the function of each file in which naming changes were required.

### GNUmakefile

This tells the compiler where to find the included files and what the name of the executable will start with when the `make all` command is executed. Thus `ebase` was changed and `src_dirs` was updated to include the new libraries that would be needed for the problem (in this case the folder Matter.)

    ebase := Main_ScalarField

    src_dirs := $(GRCHOMBO_SOURCE)/Matter   \
                etc

### Main_ScalarField.cpp

This contains the main() function and the function which runs the AMR object (which controls the setup and running of the evolution on the AMR grid). We needed to amend the includes to include the right Level file (see later)

    #include "ScalarFieldLevel.hpp"

And update the code for the template to the DefaultLevelFactory and its naming:

    DefaultLevelFactory<ScalarFieldLevel> scalar_field_level_fact(sim_params);
    ...
    setupAMRObject(amr, scalar_field_level_fact);

### ScalarFieldLevel.cpp

This is the file in which the key problem specific tasks are included, and the main one you will need to edit. There is also an .hpp header file where some of the functions and aliases are defined. 

At this stage of updating the example the naming was simply changed to reflect the change of BinaryBH to ScalarField in various places such as changing the class name to: 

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

## Step 2: Updates to physical classes in Example/ScalarField folder

To put these new routines together, one must update the ScalarFieldLevel.cpp file, which tells Chombo which problem specific routines to run at each stage in the evolution. Note that, as described in [[Structure of the code| Structure of the code (aka where is everything?)]] the overall program flow is specified in the AMR class which is a part of the Chombo code. At each stage there are hooks for users to enter physics specific routines, and it is these which are being specified in the ScalarFieldLevel class.

We also need to update the parameters and evolution variables, and add some auxiliary functions, including initial conditions.

### ScalarFieldLevel.cpp

This file tells Chombo which problem specific routines to run at each stage in the evolution. Three problem specific functions *need* to be defined in this class for the code to work:

- initialData() - defines the initial data for the metric and matter fields
- computeTaggingCriterion((FArrayBox &tagging_criterion, const FArrayBox &current_state) - specifies the tagging criteria for the AMR regrid
- specificEvalRHS(GRLevelData &a_soln, GRLevelData &a_rhs, const double a_time) - provides the evolution equations (RHS) for the metric and matter variables.

Most of the other generic level based actions are controlled in GRAMRLevel.cpp/AMRLevel.cpp, but other *optional* functions which add problem specific actions at particular stages of the AMR update are:

- specificUpdateODE(GRLevelData &a_soln, const GRLevelData &a_rhs, Real a_dt)
- postTimeStep()
- preTagCells()
- postInitialize()
- specificAdvance()
- preCheckpointLevel()
- prePlotLevel()
- postRestart()

The naming of these should be mostly self explanatory, but you can check back through the code to find exactly how they are called.

We updated the initial conditions to use a newly created initial condition class [InitialScalarData](https://github.com/GRChombo/GRChombo/blob/main/Examples/ScalarField/InitialScalarData.hpp).

    BoxLoops::loop(InitialScalarData(m_p.initial_params, m_dx), m_state_new, m_state_new, FILL_GHOST_CELLS);

The BoxLoops namespace basically tells the computer to go through all the cells in the grid on this Level and call the compute function of InitialScalarData at each one. the first m_state_new is the input data, and the second m_state_new argument is the place where the output is written.

We updated the Constraints to use the new version including matter, before each plot, in prePlotLevel(). Note that we have to create instances of our potential and scalar field classes, to use as inputs.

    Potential potential(m_p.potential_params);
    ScalarFieldWithPotential scalar_field(potential);
    BoxLoops::loop(MatterConstraints<ScalarFieldWithPotential>(scalar_field, m_dx, m_p.G_Newton),
                                                        m_state_new, m_state_new, SKIP_GHOST_CELLS);


Note how the matter_t object ScalarFieldWithPotential must also be specified in angular brackets. We have used typedef in the header file ScalarFieldLevel.hpp to define:

    // Typedef for scalar field
    typedef ScalarField<Potential> ScalarFieldWithPotential;

This avoids having to write ScalarField<Potential> as the template argument, so we can just write

    MatterCCZ4RHS<ScalarFieldWithPotential> my_ccz4_matter(scalar_field, 
                                                m_p.ccz4_params, m_dx, m_p.sigma, m_p.formulation, m_p.G_Newton); 

Finally, we add in a new tagging function [FixedGridsTaggingCriterion](https://github.com/GRChombo/GRChombo/blob/main/Source/TaggingCriteria/FixedGridsTaggingCriterion.hpp) which creates a fixed refinement grid structure:

    BoxLoops::loop(
        FixedGridsTaggingCriterion(m_dx, m_level, 2.0 * m_p.L, m_p.center), current_state, tagging_criterion);

### SimulationParameters.hpp

We first needed to include the header files Potential.hpp and InitialScalarData.hpp so that the correct form for the structs is known.
We added in all the problem specific parameters that we wanted to read in from the params.txt file, for example, to read in the scalar field amplitude for the initial conditions. This allows us to make changes to the inputs without recompiling the code.

    // Initial data for matter and potential
    double G_Newton;
    InitialScalarData::params_t initial_params;
    Potential::params_t potential_params;

and we must also implement the reading in of these params

    pp.load("G_Newton", G_Newton, 1.0);
    etc

These required input values must also be added to params.txt, unless defaults are set (but even then it is good practise to add a line in params.txt and comment it out so the existence of the param is evident).

### UserVariables.hpp

We updated the enum to include the new fields phi and Pi after the CCZ4 vars

    c_phi = NUM_CCZ4_VARS, // matter field added
    c_Pi,                  //(minus) conjugate momentum

and in the namespace we add the strings

    "phi",
    "Pi"

### DiagnosticVariables.hpp

The diagnostic variables stayed as they were, but we could have added more here as for the evolution variables.

### InitialScalarData.hpp

Initial conditions for the scalar field were written, to specify the values for phi and Pi across the grid at the start of the evolution.

Note that this class is not templated over anything, as it is only done once at the start of the simulation, and is very problem specific.

This is a good example of how to write a new set of initial conditions. It should be relatively straightforward to copy. The keys steps are:

1. Work out where you are on the grid

        Coordinates<data_t> coords(current_cell, m_dx, m_params.center);
        data_t x = coords.x
        etc

2. Calculate the values you want based on the position

        // calculate the field value
        data_t phi = m_params.amplitude *
                     (1.0 + 0.01 * rr2 * exp(-pow(rr / m_params.width, 2.0)));

3. Save them into the output state

        // store the vars
        current_cell.store_vars(phi, c_phi);
        current_cell.store_vars(0.0, c_Pi);

4. The header files provides a struct for input params which will be required for the initial conditions. This means they can be read in at runtime, rather than hard coded (which would mean that the code must be recompiled when they change).

    struct params_t
    {
        double amplitude; //!< Amplitude of bump in initial SF bubble
        std::array<double, CH_SPACEDIM>
            center;   //!< Centre of perturbation in initial SF bubble
        double width; //!< Width of bump in initial SF bubble
    };

Note that there is nothing that explicitly checks that the initial conditions which are input satisfy the constraint equations (although you can of course calculate the violation on the grid and output it in checkpoints). But it is up to you to use sensible and consistent initial conditions. Usually if you do not, the code will crash after several timesteps.