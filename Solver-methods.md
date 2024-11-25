The current version of the solver supports the use of two different methods for solving the constraint equations: **CTTK** and **Hybrid CTTK** [see this article](https://arxiv.org/pdf/2207.03125).   

The desired method is chosen in the `GNUMakefile`, by leaving the line with the desired method uncommented and commenting out the other options. For example, for using the Hybrid CTTK method, this line should be used: 

`cxxcppflags = -DUSE_CTTKHybrid` 

Then, the command `make realclean` should be used on the terminal after which the whole solver should be recompiled so that the desired method is implemented in the compilation.  

The methods themselves are coded in in the `Source/Method` folder (e.g., `CTTK.impl.hpp`). Each method defines a class, with five corresponding functions. The functions and the variables defined through them are listed below: 

- `read_params` : reads the appropriate parameters from the params.txt file 

- `solve_analytic` : computes K, Aij, and the EM tensor 

- `set_elliptic_terms` : sets the RHS of the constraint equations and the aCoef (multiplying the constraint variable in the equation) 

- `initialise_method_vars`: initialises the multigrid variables to 0 or values from params file 

- `initialise_constraint_vars` : initialises the constraint variables to 0 

In order to introduce a new method, the corresponding files should be added into the `Source/Method` folder (e.g. `MyNewMethod.impl.hpp`, `MyNewMethod.hpp`). In addition, the option has to be added to `solver_main.cpp` and the `GNUMakefile`, following the code for the existing examples (e.g., introduce `USE_MYNEWMETHOD`). 

If new variables are added, they will need to be introduced in the rest of the code (for example, in `MultigridUserVariables.hpp` and `BoundaryConditions.cpp`), but the solver can solve any number of equations, provided that the RHS, aCoef and bCoef are defined for all the variables to be solved.  

**Note on linearisation**

Any equation given to the solver has to be linearised, if not already linear. For example, in the **Hybrid CTTK** method, the equation for $\psi$ is linearised, but the equations for V1, V2 and V3 are already linear, so they are implemented as such (see the [CTTK article](https://arxiv.org/pdf/2207.03125)). Whether the equation is linearised or not will affect how the corresponding variable is updated after each solver round, since for a linearised equation what is actually being solved is the change in the variable, e.g. $\delta \psi$. The variable updates are done in the function `update_psi0` in `Source/Core/Grids.cpp`. 