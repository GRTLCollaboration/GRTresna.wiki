Yes, we know, GRTresna is a _small_ code. At first the number of files will seem underwhelming - you will quickly learn where to find things and the structure will make (lots of) sense.

The solver was designed to be easily adapted in two main ways - adding new matter sources, and changing the method for solving the constraints. The structure of the code reflects this; the main object which handles the high-level logic, `GRSolver`, takes template parameters for the method (e.g., `CTTK`) and the matter (e.g., `ScalarField`), and stores one object of each type.

## Core solver class

The `GRSolver` class lives in `Source/Core`. It stores most of the important objects, including the data for all grid variables, the simulation parameters, and the elliptic solver (`BiCGStabSolver`) inherited from Chombo. Its main methods are `setup()`, which sets the grids and initialises all the `LevelData` objects, and `run()`, which iteratively executes the various functions of the chosen solver method and checks for convergence.

This function assumes the following structure for all solver methods:

1. Solve (some) analytic part of the constraint equations
2. Solve (some) elliptic part of the constraint equations
3. Check for convergence, and return to (1) if not converged.

Note that analytic (elliptic) part can be empty, if the method is fully elliptic (analytic).

## Method classes

The various method classes live in `Source/Methods`. The methods take the chosen matter type as a template parameter, and store a pointer to the matter object (which is initialised and passed by `GRSolver`). They are expected to contain a struct (called `params_t`) containing all method-specific parameters, a function which reads these parameters, a `solve_analytic()` function to solve the analytic parts of the constraint equations, and a `set_elliptic_terms()` function which fills the grid data for the coefficients of the elliptic equations to be solved.

## Matter classes

The various matter classes live in `Source/Matter`. Like the methods, they are expected to contain a struct (called `params_t`) containing all matter-specific parameters, a function which reads these parameters, and a `compute_emtensor()` function to compute the stress-energy tensor at a specific point (given the grid variables). They may contain additional functions that are needed in `compute_emtensor`, such as configurations for the various fields and momenta (e.g., `my_phi_function()` and `my_Pi_function()` for the `ScalarField` example).

## Variables

All variables are enumerated in some file in the `Source/Variables` directory. `MultigridUserVariables` contains separate enumerations for the method variables and the matter variables, `DiagnosticVariables` enumerates the purely diagnostic variables, and `GRChomboUserVariables` enumerates the variables that are needed for the final hdf5 file to be read by GRChombo.