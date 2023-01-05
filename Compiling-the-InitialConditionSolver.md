After compiling Chombo, the Initial Conditions solver can be cloned and compiled.

To clone the repository, use the command

    https://github.com/GRChombo/InitialConditionSolver_public.git

or, if using SSH authentication,

    git@github.com:GRChombo/InitialConditionSolver_public.git

The CHOMBO_HOME shell variable should then be set as the (absolute) path to the lib folder in Chombo, using the command

    export CHOMBO_HOME=/path/to/Chombo/lib/

To compile the Solver, navigate to the InitialConditionSolver folder (with the file 'GNUmakefile') and run

    make all

If any compiler options are changed, all executables can be removed with

    make clean
