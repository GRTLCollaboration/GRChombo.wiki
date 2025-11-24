## TwoPunctures (GRChombo)

[The TwoPunctures repository](https://github.com/GRTLCollaboration/TwoPunctures) originates from the
[standalone TwoPunctures](https://bitbucket.org/relastro/twopunctures-standalone)
code which in turn comes from the original Einstein Toolkit thorn
[TwoPunctures](https://bitbucket.org/einsteintoolkit/einsteininitialdata/).

It has been modified to allow integration with GRChombo.

###  Physics

The code creates Bowen-York initial data for two puncture black holes using a
single domain spectral method. The method is described in _Marcus Ansorg,
Bernd Brügmann, Wolfgang Tichy_, "A single-domain spectral method for black hole
puncture data"
[PRD 70, 064011 (2004)](https://doi.org/10.1103/PhysRevD.70.064011)
([arXiv:gr-qc/0404056](https://arxiv.org/abs/gr-qc/0404056)).


### Using TwoPunctures initial data with the BBH example

To build this example with [TwoPunctures](https://github.com/GRChombo/TwoPunctures)
initial data, set the environment variable `TWOPUNCTURES_SOURCE` to the Source
subdirectory of the local clone of the [TwoPunctures repository](https://github.com/GRChombo/TwoPunctures)
e.g.
```bash
export TWOPUNCTURES_SOURCE=/path/to/TwoPunctures/Source
```
Then, use `make` to build the `all-tp` target using a command such as
```bash
make all-tp -j 4
```
The created executable will have the filename
```
Main_BinaryBH_TP.<config>.ex
```

To stop using TwoPunctures, undefine the `TWOPUNCTURES_SOURCE` environment variable:
```bash
unset TWOPUNCTURES_SOURCE
```
Alternatively, you can avoid defining an environment variable by defining it in
the make command:
```bash
make all-tp -j 4 TWOPUNCTURES_SOURCE=/path/to/TwoPunctures/Source
```
Note that the parameter names for TwoPunctures initial data differ to that of
the vanilla example: see [params_two_punctures.txt](./params_two_punctures.txt)
for the parameter names.