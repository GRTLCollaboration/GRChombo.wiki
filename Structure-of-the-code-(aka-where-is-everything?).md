[[Return to Making your own example| Making your own example]]

***

## Thinking about what files are needed, and where to put them

We started by copying the entire contents of the Example/BinaryBH folder into a new folder called Examples/ScalarField. This folder is where the files specific to your physics problem live. By default, all your new files and tools should be created here first.

One can subsequently move new files to the Source libraries if it is felt they would be of use for other examples (we will see in the sections on [[matter classes | Matter classes]] and [[initial conditions | Initial conditions]] what new library files were added for the Scalar Field (SF) example).

You should **never** modify existing Source files unless you have a very good reason to - they are likely to be used by other examples and you may break the code. However, you should also not just copy and paste classes wholesale to make a small modification - consider whether you can inherit from them instead. 

This step of thinking about what to add and what to reuse is very important. The idea is that any update to one class should flow through naturally to the classes that use it. If you copy a class so you can make a small modification to it, then you won't benefit from any updates made to the original at a later date, whereas if you inherit from it you will. Basically, the same code should never exist in two places - copy and paste is your enemy!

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

You should now check that everything still compiles, and that when run, the black hole binary is still executed correctly.

***

[[Continue to Matter classes| Matter classes]]

[[Return to Making your own example| Making your own example]]