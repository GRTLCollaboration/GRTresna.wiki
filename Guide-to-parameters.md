The `params.txt` file has a lot of crossover with the parameters in GRChombo examples. For example, the AMR grid parameters (such as maximum side length, or number of refinement levels) should match with the relevant GRChombo params file if the Initial Conditions Solver output will be used with GRChombo. Descriptions of these parameters can therefore be found in [Guide to Parameters - GRChombo Wiki](https://github.com/GRChombo/GRChombo/wiki/Guide-to-parameters).

The params file is also commented with descriptions (where parameter names are not self-explanatory). The parameters are roughly divided into AMR grid parameters, multigrid parameters (which control the number and tolerance of ICSolver loops), boundary conditions, the option to read from a file, and problem specific parameters.

There are also some additional solver options, such as CTTK vs Hybrid CTTK in the include_A2 parameter, setting the sign of K, and deactivating the zero mode (if boundary conditions are fully reflective/periodic).


