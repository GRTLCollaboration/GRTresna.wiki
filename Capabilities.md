Copy GRChombo and modify.

GRTresna is a code for solving initial conditions for numerical relativity simulations. This means that it solves the constraint equations in numerical relativity for valid the initial data which will be used to evolve in the evolution code.

GRTresna takes full advantage of modern parallel computing techniques, being built on the Chombo code for the solution of general partial differential equations. Its features include full adaptive mesh refinement (AMR) with block structured Berger-Rigoutsos grid generation which supports non-trivial "many-boxes-in-many-boxes" meshing hierarchies, and massive parallelism through the Message Passing Interface (MPI).

Further details on the code, its developers and their work can be found on our website www.grchombo.org. This is a good place to go to understand what types of problems the code can be used for. 

## Current key features in the public code
* CTT

* CTTK

* CTTKHybrid

* Matter

* Boundary conditions
    - periodic boundary conditions,
    - non periodic boundary conditions that allow outgoing waves (Sommerfeld), holding the boundary values constant (static), extrapolation at linear and zeroth order, and the enforcement of reflective symmetries (e.g., because the domain is symmetric in x -> -x).

* Finite differencing scheme - the code currently supports both 4th order and 6th order finite differencing in space. The latter has been found to be necessary for high fidelity BH waveforms. Time updates always use the 4th order Runge-Kutta scheme.

* Checkpointing is available to allow the user to save intermediate timesteps for restart in a simulation.

* Diagnostics

## Features coming soon to the public code but available now on branches (at user's own risk!)

* Fluid

* 

## Forthcoming features

The following are things for which we know code exists in some form with some member(s) of the collaboration. Our goal is always to add code to the public repository after a reasonable period of testing (usually after a research article using the code has been accepted for publication). However, there is sometimes a lag in this happening since we have higher standards for public code that often necessitate a rewrite of even working and well-tested code. If you plan to develop one of these features we suggest you [[Contact us | Contact us]] to see if we already have code that we can share with you (at your own risk!).

* XCTS

