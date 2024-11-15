AREEF -> Changing params file/ matter profile/ potential



The `make all` command should have created an executable called something like:

`Main_KerrScalar3d_ch.Linux.64.mpiicpc.ifort.OPTHIGH.MPI.OPENMPCC.COSMA8.Intel2022.ex`

Before executing this binary, the file parameters `output_path` and `pout_path` should be set as the full paths to wherever you would like their respective outputs.

The executable can then be run locally or submitted via a batch script on a remote cluster. Examples of how to do this are given in [Running Examples - GRChombo Wiki](https://github.com/GRChombo/GRChombo/wiki/Running-examples).

## Modifying existing examples

Copy one of the existing examples and rename the directory, e.g.,

    cp -r example/ cooler_example/

Changing the params file/ matter profile/ potential in your own example directory