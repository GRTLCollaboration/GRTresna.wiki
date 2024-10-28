Any arbitrarily chosen data for the metric and sources will not necessarily be physical. The purpose of GRTresna is to solve the initial conditions equations to generate data which is consistent with the Hamiltonian and Momentum constraints of GR. This initial data can then be used in a time evolution using numerical relativity codes like GRChombo.

GRTresna takes full advantage of modern parallel computing techniques, being built on the Chombo code for the solution of general partial differential equations. Its features include full adaptive mesh refinement (AMR) with block structured Berger-Rigoutsos grid generation which supports non-trivial "many-boxes-in-many-boxes" meshing hierarchies, and massive parallelism through the Message Passing Interface (MPI).

## Current features in the public code

GRTresna solves both the Hamiltonian and Momentum constraints of GR under a number of specific conditions - currently it works for a superposition of two black holes (Bowen York initial data) and/or a scalar field matter source configuration, with either asymptotically flat or periodic boundary conditions. It assumes the metric is conformally flat ($\tilde \gamma_{ij} = \delta_{ij}$). However, it has been designed to be highly adaptable and so many of these options will be extended in the future (see below for forthcoming features).

It outputs data in an hdf5 format that can be read in as a starting checkpoint file for GRChombo time evolution (and could be adapted for other codes with hdf5 input). A regrid condition can be set to activate adaptive mesh refinement for higher resolution in areas of interest. The code currently supports 2nd order finite differencing in space and the method of solving the elliptic equations is inherently second order.

The scalar field and its time derivative can be specified generally, although for periodic spacetimes there are additional integrability constraints on the initial data that should be satisfied in order for solutions to exist. The code has the option to use either the CTT or CTTK methods of solving the equations, or a method that we call CTTK Hybrid. Please refer to the documentation and to [this paper](https://inspirehep.net/literature/2107173) for more details. 

Whilst for matter sources we currently only have a scalar field, the methods are templated such that one could replace this straightforwardly with another matter type by copying the scalar field and changing the methods to calculate its energy density and momentum density appropriately.

## Forthcoming features

The following are things for which we know code exists in some form with some member(s) of the collaboration. Our goal is always to add code to the public repository after a reasonable period of testing (usually within 6 months of a research article using the code has been accepted for publication). However, there is sometimes a lag in this happening since we have higher standards for public code that often necessitate a rewrite of even working and well-tested code. If you plan to develop one of these features we suggest you [[Contact us | Contact us]] to see if we already have code that we can share with you (at your own risk!).

* XCTS - this alternative solution methods is being implemented by Liina Cheng-Jukko (KCL)

* Non conformal flatness - this will be added by Sam Brady (QMUL)

* Proca fields - these will be added by Zipeng Wang (JHU)

* Read in data from hdf5 or text files - these methods will be added by Areef Waeming (QMUL)


