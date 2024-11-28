Once you have the output file `InitialConditionsFinal.3d.hdf5`, and have checked it looks sensible, you can use it to start a full NR evolution in [GRChombo](https://github.com/GRTLCollaboration/GRChombo) as follows.

## For the ScalarFieldBH example

You should load the file in the corresponding ScalarFieldBH example [here](https://github.com/GRTLCollaboration/GRChombo/tree/main/Examples/ScalarFieldBH).

You should simply need to uncomment the line

`# restart_file = /path/to/InitialConditionsFinal.3d.hdf5`

in the `params.txt` file, to provide the full path to your `InitialConditionsFinal.3d.hdf5` file. The examples are set up so that the relevant parameters of the grid, such as `L` and `N` match. If you amend these values you will need to amend them in the GRChombo params file accordingly. 

Note that the code can cope with a change in the mesh hierarchy between the solver and the evolution code, but will expect the fundamental features, like the domain size and coarsest resolution, to be the same. It also expects the naming of the user variables to be the same as the output variables of the solver. In general if you don't do this you will get a (reasonably) informative error in the `pout.*` files of the evolution code. [This method of checking params](https://github.com/GRTLCollaboration/GRChombo/wiki/Guide-to-parameters#checking-parameters-are-sensible) without running the code fully may be helpful in debugging.

## For the ScalarFieldCosmo example

This works in the same way, but you should load the `InitialConditionsFinal.3d.hdf5` file into the corresponding ScalarFieldCosmo example [here](https://github.com/GRTLCollaboration/GRChombo/tree/main/Examples/ScalarFieldCosmo).