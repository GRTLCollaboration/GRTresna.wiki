
Currently, this solver is written in a way that assumes that you are using the scalar field as the only matter type. Modifying the code so that you can use another matter type (e.g. vector field or fluid) requires changing many of the source files. It is doable, however, especially if the CTTK or Hybrid-CTTK method is the preferred scheme for solving the constraint equations. The steps for switching to another matter type are outlined below.

Note that changes have to be done outside of the `Examples` folder, so it is recommended to start from a fresh copy of `InitialConditionSolver_public`. 

## Matter class
The scalar field description is located at `ScalarField.hpp` and `ScalarField.cpp` in `Source/Matter`. 
The three main functions inside `ScalarField.cpp` are `read_params`, `initialise_matter_vars`, and `compute_emtensor`. 

The `read_param` function simply reads parameters in the `params.txt` file to the `params_t` struct defined in `ScalarField.hpp`. Modify `read_params` and `params_t` to suit your new matter type's need for parameter read-ins. The `initialise_matter_vars` initialises the matter variables. The functions that describe these initial distributions can be written in the `MyMatterFunctions.cpp` in the `Example` folder. Note that these functions need to be declared in `ScalarField.hpp`. The `compute_emtensor` function is the place to calculate the 3+1 decomposed stress-energy tensor `rho` and `Si` based on variables of your new matter type. Note that if you need the metric variables to calculate these stree-energy tensor components, the `psi_0` calculation in `ScalarField.cpp` can be used to get the conformal factor of the metric. If derivatives are needed, you can use `get_d1` in `DerivativeOperators` to take derivatives of grid variables. See the original `ScalarField.cpp` for examples. Additionally, you need to mention the "names" of the matter variables. We will define these names at a later step.

At the time of writing this wiki, several functions inside `ScalarField.hpp` are being transferred to `MyMatterFunctions.cpp` inside the specific example folder. When making a new matter type, you are free to move content around between these two files. If multiple examples are needed with the new matter type, it would be best to move example-specific contents into the `MyMatterFunctions.cpp` and leave the consistent functions in the `Source` folder.

After these changes are made, make a copy of these two files in the same folder and rename them to describe your matter type. Make sure to also change the header guards (if the scalar field matter type is no longer needed, deleting them might reduce compiling errors). 

## Main file

The functions in the `solver_main.cpp` located in the root directory are templated over the matter class. Replace all mentions of "ScalarField" with the name of your new matter in this file.

## Variable definitions
In `Variables/MultigridUserVariables.hpp`, edit the matter variables in the second `enum` curly brackets. You can add as many as needed. Make sure to leave the `= NUM_METHOD_VARS` intact in the first line. This defines the grid variable names, so make sure that those used in the stress-energy tensor calculations are included here. Then, under the namespace `MultigridUserVariables`, add the strings that define how these variables are called in the hdf5 output files. Under `vars_parity`, define the parity of these new variables according to whether they are scalars or tensor components. This is necessary especially if you take advantage of the symmetry of your problem to simulate only parts of the domain.

Variables for the final output data for GRChombo need to be defined. You can do this in `Variables/GRChomboUserVariables.hpp`. If you want the final output hdf5 file to be used as a GRChombo checkpoint file without further processing, you need to define the variable names the same way you define them in your time evolution code. These variables will probably describe the same matter variables as those defined in `Variables/MultigridUserVariables.hpp`. Technically you can give them the same names, but we recommend giving them slightly different names to avoid confusion.

Finally, go to `tools/WriteOutput.H`, and modify the `set_output_data` function to transfer the values to the GRChombo variables.

## Additional constraints
You might need to solve additional constraint equations related to your new matter variables. Depending on your need, you might wish to solve it algebraically or numerically. Both can be achieved with modifying the CTTK method in `Methods/CTTK.impl.hpp`.



