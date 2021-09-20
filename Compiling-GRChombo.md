Once you have Chombo compiled and working, you can then compile GRChombo (note that this uses the tools of Chombo, it doesn't duplicate them, so you do need to download and compile both codes).

Clone the GRChombo repository locally using

    git clone https://github.com/GRChombo/GRChombo.git

If you plan to make significant changes to the code, we recommend you create your own fork, so that you can store your updates to the code. Please do not create branches in the GRChombo repository unless you have contacted us about an update.

Set the shell environment variable `CHOMBO_HOME` as the path to the Chombo library. Usually the command for this is something like:

    export CHOMBO_HOME=/path/to/Chombo/lib

This can also be added to the `.bash_rc` or `.profile` file in your home directory so it is set automatically each time you login.

Go to `Examples/BinaryBH` and run

    make all

This should compile without errors. See [[Compilation FAQ|Compilation FAQ]] for advice on common errors.

If this example works, go to the base GRChombo directory and run

    make test -j 8

This will make the tests in parallel using 8 ranks. To run the tests use

    make run

which is often easier to read if not done in parallel. To make all the examples use

    make examples -j 8

You can also compile and run the tests, and compile the examples in one go with the command

    make all

but then you have to do it all in parallel or all in serial.

If you subsequently change compiler options, use the command

    make clean

or

    make realclean

To start the compilation from a clean slate or change the `XTRACONFIG` variable in the Chombo `Make.defs.local`.
