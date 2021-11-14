## Welcome to the GRChombo wiki!

We have put together the following set of documentation which we hope will help you to get started using GRChombo.

Here are some suggestions on where to start depending on what you want to know:

* I want to know if GRChombo is the right code for my research project

The current capabilities of the GRChombo code are detailed on the page [[Capabilities | Capabilities]]. There are more detailed descriptions of some key features in [[Existing tools | Existing tools]].

* I want to know how to compile and run some examples to see how it works, like a binary black hole merger

You will need to follow the [[Getting started|Getting started]] part of the wiki. It is designed to be worked through sequentially and assumes only a basic knowledge of the command line. Note that although some guidance on laptop compilation is given, to run any kind of meaningful example you will need access to a high performance computing cluster.

* I have some experience in numerical relativity and want to understand how to use and amend the code for my research project

You will probably still need to follow the compilation instructions in [[Getting started|Getting started]] before moving on to the sections on [[Doing physics with GRChombo | Doing physics with GRChombo]]. These pages only give a broad outline of the structure of the code and our design philosophy for how to add new examples. If you need further guidance you should [[Contact us | Contact us]], and we will do our best to help. (However, note that the informal GRChombo motto is "if you want it, you build it".) Please note our [[License | License]] and [[Citation | Citation]] guidance.

* I use GRChombo and I want to report a bug

Please file an issue in GitHub detailing the exact version of the code you are using and provide sufficient detail for us to recreate the problem. You can also [[Contact us | Contact us]], but raising an issue is preferred if the problem is code related.

DISCLAIMER: Whilst we have done our best to only include things which are well tested, we can't guarantee that everything works perfectly. Use of GRChombo is at your own risk!

## Contents

* [[Home | Home]]
  * [[Capabilities | Capabilities]]
  * [[License | License]]
  * [[Citation | Citation]]
  * [[Doxygen documentation | Doxygen documentation]]

* [[Getting started|Getting started]]
  * [[Prerequisites | Prerequisites]]
  * [[Compiling Chombo | Compiling Chombo]]
  * [[Compiling GRChombo | Compiling GRChombo]]
  * [[Running examples | Running examples]]
  * [[Running the BinaryBH example | Running the BinaryBH example]]
  * [[Visualising outputs|Visualising outputs]]
  * [[Hands on example|Hands on example]]
  * [[Hands on example with Brill waves|Hands on example with Brill waves]]

* [[Doing physics with GRChombo | Doing physics with GRChombo]]
  * [[Existing examples | Existing examples]]
  * [[Guide to parameters | Guide to parameters]]
  * [[AMR and tagging | AMR and tagging]]
  * [[Existing tools | Existing tools]]
      * [[Initial Condition Solver | Initial Condition Solver]]
      * [[Apparent horizon finder | Apparent horizon finder]]
      * [[Extraction and integration | Extraction and integration]]
  * [[Adding an example|Adding an example]]
      * [[Structure of the code (aka where is everything?) | Structure of the code (aka where is everything?)]]
      * [[A new Example folder | A new Example folder]]
      * [[Hands on example with domain walls|Hands on example with domain walls]]
      * [[Hands on example with Brill waves|Hands on example with Brill waves]]
      * [[Additions to Source code | Additions to Source code]]
      * [[Using Clang Format | Using Clang Format]]
  * [[Updating your branches | Updating your branches]]
  * [[Performance optimisation | Performance optimisation]]
  * [[Convergence testing | Convergence testing]]

* [[Tips and tricks|Tips and tricks]]
  * [[Compilation FAQ|Compilation FAQ]]
  * [[Debugging tools|Debugging tools]]
  * [[Visualisation tips|Visualisation tips]]
  * [[Useful resources|Useful resources]]

* [[Contributing to GRChombo | Contributing to GRChombo]]
  * [[Updating the code | Updating the code]]
  * [[Updating the wiki | Updating the wiki]]
  * [[Coding conventions | Coding conventions]]

* [[Contact us | Contact us]]