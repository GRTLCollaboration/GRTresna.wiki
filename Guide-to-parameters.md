Although many of the parameters in the `params.txt` file are self explanatory and commented, this page aims to provide a comprehensive description of all the non-problem-specific parameters available in the existing examples.

Note that a hash `#` denotes a comment and the rest of the line will not be read, so to activate a parameter this should be removed at the start of the line. Parameters that are unlikely to change are set to defaults, and the corresponding values are commented out in the `params.txt` file so they are easy to identify.

## Solver parameters

* `max_NL_iterations` sets the number of NL loop iterations.
* `HamMom_tolerance` sets the required tolerance of the solver to exit the NL loop and write the solution in an hdf5 file.

# I/O parameters
`input_filename` is the filename where the readin data is stored Outputs/SourceData_chk000001.3d.hdf5 
`output_path` = Outputs/ is the directory where the solver hdf5 files will be written to
`output_filename = InitialConditionsFinal.3d.hdf5` is the filename for the converged solution, which should be used as restart checkpoint in the evolution code.
`solver_filename` is the filename prefixes output during the simulation. We recommend only writing these files during the development stage, as they tend to slow the performance of the code when these files are heavy.

in asymptotically flat space set
initial scale factor a0 = psi_reg**2
* `psi_reg` initial value of the conformal factor.
* `sign_of_K` specifies whether the spacetime is initially expanding (`sign_of_K = -1`) or collapsing (`sign_of_K = +1`) via K = `sign_of_K` sqrt(K^2).

* `method_compact` chooses the decomposition of the vector Laplacian. Set it to `0` for non-compact sources (e.g. cosmological spacetime) and `1` for compact source (e.g. asymptotically flat). See Appendix A.2 in the [CTTK paper](https://arxiv.org/abs/2207.03125).

for fully reflective or periodic, you might need to deactivate zero mode (only if solving for psi)
`deactivate_zero_mode` = 0 (do we want to include this? Maybe no..)

Some other parameters related to the linear multigrid solver are defaulted as we expect the user will not need to change them in standard scenarios:
* spatially-varying aCoef and bCoef are set in the example itself see SetLevelData.cpp, we expect alpha = 1 and beta = -1 (for pure laplacian, alpha = 0, beta=-1)
`alpha` = 1.0
`beta`  = -1.0
* `numMGsmooth` sets the number of GSRB smooths before and after MG coarsening
* (not used?) preCondSolverDepth = 1
* `num_mg`     = 1
* `numMGIterations` sets the number of MG v-cycles in the preconditioner
* `max_iterations` sets the maximum number of iterations of the linear solver
* `tolerance` is the linear solver tolerance for declaring convergence. It is defaulted to `5.0e-7`.
* `hang` sets the solver tolerance for deciding when we are hung. It is defaulted to `1.0e-11`. 
* `coefficient_average_type` specifies how to average face-centered coefficients to coarser multigrid levels. It can be arithmetic or harmonic. It is currently defaulted to arithmetic


For the other parameters, we refer to the GRChombo wiki, which describes those [params.txt](https://github.com/GRChombo/GRChombo/blob/main/Examples/BinaryBH/params.txt) in the current BinaryBH example.

## Filesystem parameters
   * `verbosity` can be set to 0, 1, 2,... . Generally, the higher it is set, the more information is output to the `pout` file from each MPI rank (or just `stdout` if running in serial). GRChombo currently does not do anything different above 2 but the underlying Chombo library may output more up to 5.
   * Each checkpoint/plot filename prefix will be appended with a 6 digit number corresponding to the time step on the coarsest level, the number of spatial dimensions (which should be 3 for these examples) and the hdf5 file extension. For example if the prefix is set to `BinaryBH_`, then a checkpoint file from the 10th coarse time step will have name `BinaryBH_000010.3d.hdf5`. **Reword**
   * If a directory is not explicitly specified, then files will be output to the directory in which the binary has been executed. The can be overwritten but providing a base directory in `output_path`, which needs to exist at runtime. Generally, when running on a cluster, you'll want to change it to some local scratch storage or a space with fast I/O. Refer to your cluster documentation/administrator for help with this. 
   * Note that Unix style relative paths, for example `../filename-prefix`, will probably not work and you should use absolute paths.
   * If you need to restart a run from a checkpoint file for whatever reason (usually because you ran out of time or the system crashed), uncomment (remove the `#`) before `restart_file` and set it to the full checkpoint filename (including the absolute path if different from where the binary is executed). **Reword**
   * By default 3 folders will be created in `output_path` to store the hdf5 files for checkpoints and plot files `hdf5`, the output from processors `pout` and any data files generated `data`. These names can be amended by passing values for `hdf5_subpath`, `pout_subpath` and `data_subpath`. These subfolders do not need to exist at runtime and will be created. **Reword**
   * During the simulation each MPI process outputs data on what it is doing to the `pout` folder. Setting `print_progress_only_to_rank_0` to 1 is usually a sensible thing to do as a lot of the output is duplicated between processors. Note that since each processor acts on a different part of the grid, different processors may encounter different issues - e.g. in detecting Nans - so you should check all pout files if your job stops suddenly (a useful command is `grep -r 'Nan' pout/`). This command just stops the output of data which indicates the current speed and time step on each level, which in general is redundant between processes.

## Grid parameters
* `N1`, `N2` and `N3` are the number of cells on the coarsest level along each dimension. Note that this needs to be a multiple of the `block_factor` (minimum box size). For general 3-dimensional problems, you'll probably want to set them to the same value but for problems that are essentially 2 or 1-dimensional dynamically, you can set different values appropriately. **Reword**
* `L` is the coordinate length of the longest side of the grid. The spatial step size `dx` on the coarsest level is `L`/`Nmax` where `Nmax` is the maximum of `N1`, `N2` and `N3`. Note that `dx` is the same along each dimension, even if the N values differ. **Reword**


For more information on GRChombo's implementation of the Berger-Rigoutsos AMR algorithm, see §3.1.2 of [[ Katy Clough's PhD thesis | https://arxiv.org/abs/1704.06811 ]]. The following bullet points will assume some familiarity with it.

* `max_level` is the maximum number of refinement levels above the coarsest level, so there are `max_level` + 1 levels in total.
* `refine_threshold` is the overall threshold which is used to decide whether or not to tag the cell. For more information on tagging criteria see [[AMR and tagging | AMR and tagging]].
* `max_grid_size`, alias 'max_box_size' is the maximum number of cells along each dimension of a box (the boxes are the subsets of the grid which are shared between processors). This should definitely be greater than or equal to 8 and probably around 16 or 32 but no larger.
* `block_factor`, alias 'min_box_size' is the minimum number of cells along each dimension of a box. This should ideally be an integer multiple of the vector width for doubles e.g. 8 for AVX-512 (assuming you've compiled with the appropriate flags) and probably shouldn't be smaller as then the high number of ghost cells can cause memory issues. It must be a power of 2 (for a `ref_ratio` of 2).
* You may want to set `max_grid_size` and `block_factor` to the same value (e.g. 16) so that you know exactly how large each box is going to be. This will make it easier to optimise [[ load balancing | https://github.com/GRChombo/GRChombo/wiki/Performance-optimisation#load-balancing ]].
* `tag_buffer_size` is the number of additional cells that are added to tagged regions to smooth them out, and defaults to 3. **Just buffer size?**
* `grid_buffer_size` controls the number of cells between the boundaries of the AMR grids at different resolutions. It defaults to 8. This can be set higher to "space out" the grid hierarchy more - it will tend to increase the size of coarser levels to achieve this, rather than reducing the size of finer ones. 
* `fill_ratio` is the minimum proportion of cells in a box that need to be tagged for regridding to occur.
* `num_ghosts` is the number of ghost cells in each direction for each level. Three are required to enable the 6th order spatial derivatives used for Kreiss Oliger and the 4th order finite difference stencils. (If 6th order stencils are selected it should default to 4 automatically.)
* `center` should default to the centre of the grid, taking into account any symmetries, but can be overwritten.

## Boundary Conditions parameters
* `isPeriodic` is a vector of boolean values corresponding to whether the grid boundaries along each dimension are periodic or not. If one wants to have periodic boundary conditions it should be set to 1 1 1. However, CTTK also has extrapolating boundary and reflective conditions in which case isPeriodic should be be 0 0 0 and the precise condition must be chosen by using the additional parameters below.
* `hi_boundary` and `lo_boundary` are two 3d vectors that each component carries information about the boundary conditions of the coordinate at the high and low part of the simulation box. They should be set to 0 for extrapolating and 1 for reflective. For example, if one wanted to have reflective boundary condition for the lower boundaries and extrapolating for the upper, the vectors should be set to `lo_boundary = 1 1 1` and `hi_boundary = 0 0 0`.


* `G_Newton` is the Gravitational Constant, $G$, in geometric units. The default is 1.0, but if you have a field with a very small energy density, you may wish to keep the field values of order 1 and absorb the smallness into $G$.


JOSU TO DO AND TIDY PARAMS MATT TO HELP

