
Currently, this solver is written in a way that assumes that you are using the scalar field as the only matter type. Modifying the code so that you can use another matter type (e.g. vector field or fluid) requires changing many of the source files. It is doable, however, especially if the CTTK or Hybrid-CTTK method is the preferred scheme for solving the constraint equations. The steps for switching to another matter type are outlined below.

Note that changes have to be done outside of the `Examples` folder, so it is recommended to start from a fresh copy of `InitialConditionSolver_public`. 

## Matter class
The scalar field description is located at `ScalarField.hpp` and `ScalarField.cpp` in `Source/Matter`. 
The three main functions inside `ScalarField.cpp` are `read_params`, `initialise_matter_vars`, and `compute_emtensor`. 

The `read_param` function simply reads parameters in the `params.txt` file to the `params_t` struct defined in `ScalarField.hpp`. Modify `read_params` and `params_t` to suit your new matter type's need for parameter read-ins. The `initialise_matter_vars` initialises the matter variables. The functions that describe these initial distributions can be written in the `MyMatterFunctions.cpp` in the `Example` folder. Note that these functions need to be declared in `ScalarField.hpp`. The `compute_emtensor` function is the place to calculate the 3+1 decomposed stress-energy tensor `rho` and `Si` based on variables of your new matter type. Note that if you need the metric variables to calculate these stree-energy tensor components, the `psi_0` calculation in `ScalarField.cpp` can be used to get the conformal factor of the metric. In this function you need to mention the "names" of the matter variables. We will define these names in a later step.

After these changes are made, make a copy of these two files in the same folder, and rename them to describe your matter type. Make sure to also change the header guards (if the scalar field matter type is no longer needed, deleting them might reduce compiling errors). 

## Main file

The functions in the `solver_main.cpp` located in the root directory are templated over the matter class. Replace all mentions of "ScalarField" with the name of your new matter in this file.

## Variable definitions


