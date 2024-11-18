In this part, we will play with the existing examples by modifying them a bit. For instance, we will choose `KerrBHScalarField` to be modified.

## Modifying existing examples

Go to the Examples folder and copy the whole folder of an example and rename it. In this case `KerrBHScalarField`, you can simply use the following command,

    cp -r KerrBHScalarField/ myCoolerKerrBHScalarField/

Before diving into your creativity, you might want to change the main file name `Main_KerrScalar.cpp` to `Main_myCoolerKerrScalar.cpp` and `ebase = Main_myCoolerKerrScalar` in `GNUmakefile`.

Now, you are ready to mess around with the example.

### Parameters

In the `params.txt`, you can change the solver, filesystem, grid and boundary conditions parameters of the example. Please have a look at [[Guide to parameters | Guide to parameters]] for a comprehensive description of these parameters.

### Matter Profile and Potential

The default scalar field profiles are set as Gaussian functions, both for the field profile and the momentum, with a quadratic potential. These can be changed within the `MyMatterFunctions.cpp` to the new profiles and potential of your interests. 

***

The `make all` command should have created an executable called something like:

`Main_myCoolerKerrScalar3d_ch.Linux.64.mpiicpc.ifort.OPTHIGH.MPI.OPENMPCC.COSMA8.Intel2022.ex`

Before executing this binary, the file parameters `output_path` and `pout_path` should be set as the full paths to wherever you would like their respective outputs.

The executable can then be run locally or submitted via a batch script on a remote cluster. Examples of how to do this are given in [Running Examples - GRChombo Wiki](https://github.com/GRChombo/GRChombo/wiki/Running-examples).

Once your own version of the example runs without error, you can do a convergence test to see if the result initial condition data is converged. To do so, simply follow the instructions given in [[Convergence testing | Convergence testing]].