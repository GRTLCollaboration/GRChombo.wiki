[[Return to Making your own example| Making your own example]]

The hierarchy of the code is:

1. Chombo
2. GRChombo
3. Specific Examples

...

A useful pdf guide on this topic from the latest GRChombo training day can be found in [[Useful resources | Useful resources]].

***

## Thinking about what files are needed, and where to put them

We started by copying the entire contents of the Example/BinaryBH folder into a new folder called Examples/ScalarField. This folder is where the files specific to your physics problem live. By default, all your new files and tools should be created here first.

One can subsequently move new files to the Source libraries if it is felt they would be of use for other examples (we will see in the sections on [[matter classes | Matter classes]] and [[initial conditions | Initial conditions]] what new library files were added for the Scalar Field (SF) example).

You should **never** modify existing Source files unless you have a very good reason to - they are likely to be used by other examples and you may break the code. However, you should also not just copy and paste classes wholesale to make a small modification - consider whether you can inherit from them instead. 

This step of thinking about what to add and what to reuse is very important. The idea is that any update to one class should flow through naturally to the classes that use it. If you copy a class so you can make a small modification to it, then you won't benefit from any updates made to the original at a later date, whereas if you inherit from it you will. Basically, the same code should never exist in two places - copy and paste is your enemy!

***

[[Return to Making your own example| Making your own example]]