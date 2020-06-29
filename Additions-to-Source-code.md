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

***

[[Return to Making your own example| Making your own example]]