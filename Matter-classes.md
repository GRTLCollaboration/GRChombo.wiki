[[Return to Making your own example| Making your own example]]

***

## New Source library classes in Matter folder

If you are writing something that you are likely to reuse, it may be appropriate to write a new library file.

In this case, we wanted to update the bare CCZ4 equations for the vacuum case (with cosmological constant) to include a matter field. Many different types of matter are possible, but they result in the same update to the gravity field variables given the relevant Energy-Momentum (EM) tensor. In order to make the code reusable it was therefore sensible to split the update into two levels:

* A class which, given a specific matter type matter_t (over which the class is templated), would calculate the relevant update (rhs) from the field equations. We called this MatterCCZ4. Clearly this needed to reuse a lot of the CCZ4 code, so it inherited from it.

* A class for the matter type matter_t which would generate the EM tensor for the relevant matter type (in this case a scalar field), and also perform the correct evolution for the matter fields (in this case the evolution equations for phi and Pi which result from the Klein Gordon equation in a curved background).

Thus if another user wishes to evolve a scalar field, but just with different initial conditions, both classes can be reused without modification. If they wish to use another matter type such as a fluid, then the first could be used, but another matter_t class, based on ScalarField, would need to be written. Such a matter class would be an example of something appropriate to include in the libraries rather than the example files, as it could potentially be reused by others. 

We also added a library file to offer an alternative ''evolution'' - in fact a relaxation to give more exact initial conditions for the conformal factor chi - and a modified version of the constraints calculation. Both of these are again templated over the matter type so that they can be reused for other types of matter.

Finally, since one motivation for the work was to consider different self interaction potentials V(\phi) for the scalar field, the ScalarField class was itself templated over a Potential class.

You should look over the files and try to understand how they work. Some key points are noted below to guide you on the thought process, but the files themselves are heavily commented.

### MatterCCZ4

This class inherits from the CCZ4 class, which enables it to access the RHS update already implemented in the vacuum case. The benefit of inheriting, rather than rewriting the CCZ4 class, is clearly readability and modularity - should we wish to make a small amendment to the CCZ4 class (we spot a bug in one of the equations, for example), we only need to change the code in one place.

In order to make this code reusable for different matter types it was templated over a matter class, matter_t. This matter class must be able to compute the 3+1 components of the energy momentum (EM) tensor, and update the evolution of the matter fields, but these functions are specific to the matter class and thus not specified explicitly in MatterCCZ4.

The practical effect of this templating is that the class will not exist unless a matter type is specified in the angular brackets, for example, MatterCCZ4<ScalarField> would be specified so the compiler knows to build the class with matter_t = ScalarField.

However, as we will see, ScalarField is itself templated over a Potential class, thus you will actually see

    MatterCCZ4<ScalarField<> > //Default potential which sets V(\phi) = 0

or

    MatterCCZ4<ScalarField<Potential> > // User specified Potential class

The compute function (which is what is called on each cell in the box) computes the rhs from CCZ4 for the CCZ4 variables, and then adds the changes to these resulting from the presence of the matter components, for any given energy momentum tensor. It then requests that the matter_t class adds in the rhs for the matter components (whatever they are).

### ScalarField

This is an example of a matter_t, which computes the energy momentum tensor for use in other classes. It also calculates the updates for the matter field variables phi and Pi, using the Klein Gordon equation in curved space, and specifies the struct for the matter variables.

Again it is advisable to read through this class and try and understand the effect of each line. 

It is templated over a potential which is defaulted to the DefaultPotential class. In this the self interaction potential of the field V(phi) is set to zero.

The code is slightly long winded in places - for example, it passes vars.phi and vars.Pi separately when they are already part of the vars object passed elsewhere. Whilst this may seem inefficient, it allows the code to be reused where there are multiple fields - for example, in a complex scalar field. An example illustrating this should be released shortly.

### MatterConstraints

This class inherits from the CCZ4 constraints file, and simply adds in the contributions from the EM Tensor (for a given matter_t object) to the Hamiltonian and Momentum constraints. 

It is thus also templated over a matter type matter_t, which in this case is ScalarField.

Note that it allows the user to set the value of Newton's constant, which can be useful if one wishes to remove the backreaction of the field onto the metric, whilst still evolving the scalar field on a curved background.

### ChiRelaxation

This file calculates the relaxation of the conformal factor, chi, to obtain initial conditions satisfying the Hamiltonian Constraint. It assumes that all other variables are fixed and satisfy the momentum constraints independently of the value of chi.

The basic idea is that we can turn the elliptic Hamiltonian constraint into an evolution equation that has the form of a diffusion equation.

    dchidt = constant * Hamiltonian constraint (which contains d2chidx)

Thus the time independent solution reached satisfies Ham = 0.

The method is rather inefficient, and could be improved, but will eventually converge on the right solution if one exists. The constant sets the speed of the relaxation, which must be below a certain value to prevent numerical instabilities. 

It is also templated over a matter_t class, as it relies of the form of the EM tensor.

### PhiAndKTaggingCriterion

We provide a new tagging criterion which is based on the gradients of the field phi and the trace of the extrinsic curvature K.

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

***

[[Continue to Initial conditions| Initial conditions]]

[[Return to Making your own example| Making your own example]]