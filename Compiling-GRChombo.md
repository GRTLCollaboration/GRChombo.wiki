Checkout the GRChombo repository using

    git clone <path to repo>

If you plan to make significant changes to the code, we recommend you create your own fork, so that you can store your updates to the code. Please do not create branches in the GRChombo repository unless you have contacted us about an update.

Set $CHOMBO_HOME as the path to the Chombo installation library, and $GRCHOMBO_HOME as the path to GRChombo. Usually the commands for this are something like:

    export CHOMBO_HOME=~/Chombo/lib
    export GRCHOMBO_HOME=~/GRChombo/lib

These can often be added to the .bash_rc or .profile file in your home directory so they are set automatically each time you login. 

Go to Examples/BinaryBH and type

    make all

This should compile without errors. See [[Compilation FAQ|Compilation FAQ]] for advice on common errors.