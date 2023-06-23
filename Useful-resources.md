## GRChombo

Several members of our collaboration completed their PhDs whilst working on GRChombo, and their theses are a useful source of information about the code and how it is used in research:

* [Numerical Simulations of Instabilities in GR](https://doi.org/10.17863/CAM.30498) by M. Kunesch
* [Applications of Numerical Relativity Beyond Astrophysics](https://doi.org/10.17863/CAM.7743) by S. Tunyasuvunakool
* [Scalar fields in Numerical Relativity](https://inspirehep.net/literature/1594710) by K. Clough
* [Exotic Compact Objects in Numerical Relativity](https://inspirehep.net/literature/1813886) by T. Helfer
* [The role of strong gravity in the early universe](https://inspirehep.net/literature/2127265) by J. Aurrekoetxea
* [Numerical modelling of gravitational wave sources in general relativity](https://doi.org/10.17863/CAM.98056) by M. Radia

The collaboration meets semi-regularly for a catch up and to plan future work. Once a year this includes a "Learn the code" day where more experienced members give training sessions on key aspects of the code. Some slides from previous meetings are provided below:

### April 2020

* [Introduction](files/MeetingApril20/GRChombo_Intro.pdf "GRChombo intro") by K Clough

* [Parameters](files/MeetingApril20/GRChombo_ParametersGuide.pdf "GRChombo params") by A Drew
 
* [AMR](files/MeetingApril20/GRChombo_AMR.pdf "GRChombo AMR") by M Radia

* [AH Finder](files/MeetingApril20/GRChombo_AHFinder.pdf "GRChombo AH Finder") by T Franca

* [Building, Profiling and Debugging](files/MeetingApril20/GRChombo_building_basicprofiling_debugging.pdf "GRChombo Building, Profiling and Debugging") by M Radia (Google Slides with animations [[ here | https://docs.google.com/presentation/d/1vxwoTSgXyT2O4RzvDACD_kuABFV7LTP4U9ZAN2wlXSM/edit?usp=sharing ]])

* [Load Balancing](files/MeetingApril20/GRChombo_LoadBalancing.pdf "GRChombo Load Balance") by T França

* [Visualisation](files/MeetingApril20/GRChombo_Visualisation.pdf "GRChombo Visualisation") by C Joana

### April 2022

* [Introduction](files/MeetingApril22/GRChombo_Intro.pdf "GRChombo intro") by K Clough

* [Parameters](files/MeetingApril22/GRChombo_ParametersGuide.pdf "GRChombo params") by A Drew

* [Building, Profiling and Debugging](files/MeetingApril22/GRChombo_Building.pdf "GRChombo Building, Profiling and Debugging") by M Radia (Google Slides with animations [[ here | https://docs.google.com/presentation/d/1vxwoTSgXyT2O4RzvDACD_kuABFV7LTP4U9ZAN2wlXSM/edit?usp=sharing ]])

* [Load Balancing](files/MeetingApril22/GRChombo_LoadBalancing.pdf "GRChombo Load Balance") by D Traykova

* [Tagging](files/MeetingApril22/GRChombo_Tagging.pdf "GRChombo Tagging Criteria") by E de Jong

* [AH Finder](files/MeetingApril22/GRChombo_AHFinder.pdf "GRChombo AH Finder") by T Franca

* [Visualisation VisIt](files/MeetingApril22/GRChombo_VisVisIt.pdf "GRChombo Visualisation - yt and VisIt") by C Joana

* [Visualisation Paraview](files/MeetingApril22/GRChombo_VisParaview.pdf "GRChombo Visualisation - yt and VisIt") by T Evstafyeva

(Note that some of the advice in these may now be out of date, so in cases of conflict with the wiki, you should consider the wiki the most accurate.)

## Numerical Relativity (NR)

There are many useful introductions to NR, but we recommend in particular the following open source resources:

* [[ Living Reviews in Relativity | http://www.springer.com/gp/livingreviews/relativity/lrr-articles ]] has a dedicated section on Numerical Relativity.
* [[ Eric Gourgoulhon's notes on NR | https://arxiv.org/abs/gr-qc/0703035 ]] give a detailed introduction to the ADM decomposition, with a focus on the geometric interpretation.

The textbooks of Alcubierre, Baumgarte & Shapiro, and Shibata are also bookcase essentials for anyone working in NR.

## Useful C++ resources

Style guide for C++
https://google.github.io/styleguide/cppguide.html

Basic guide to C++
https://www.tutorialspoint.com/cplusplus/index.htm

One should review in particular the sections on classes and templating, which are both used extensively in the code.

## Courses about C++/ cluster usage 

All these places offer courses relevant for scientific programming, best check them regularly 

* https://www.archer.ac.uk/training/ 
* https://training.prace-ri.eu/
* https://extremecomputingtraining.anl.gov/ ( ATPESC - yearly course, typically around a week. Recommended for more advanced students)
* https://learn.tacc.utexas.edu/ 
* https://portal.xsede.org/training/overview 

## HPC cluster usage

Most machines have their own webpages which give a guide to usage, and tell you things particular to each machine, like compilers available, the job submission system, where to store your data etc.

The Rosetta stone of job submission commands is here:
https://slurm.schedmd.com/rosetta.pdf

Some useful commands:

    - 'passwd' can be used to change your login password.
    - 'grep' to search for text in your files 

## Git guide

A comprehensive guide to git:

https://www.tutorialspoint.com/git/git_quick_guide.htm

in particular, a useful guide to "rebase a branch to master" is

https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/How-to-Git-rebase-a-branch-to-master-example

## VisIt

The VisIt wiki is here:

http://www.visitusers.org/index.php?title=Main_Page

and the user manual is here:

http://visit-sphinx-user-manual.readthedocs.io/en/latest/

## yt

The yt package is also useful for analysing data, and has an excellent cookbook containing examples:

http://yt-project.org/doc/index.html

## Miscellaneous

A very useful GUI tool to compare two directories is Meld:

https://meldmerge.org/
