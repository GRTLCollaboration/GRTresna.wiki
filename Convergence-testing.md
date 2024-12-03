A key step in numerical simulations is performing convergence tests, since a numerical solution cannot be trusted without the convergence being verified. Convergence tests also allow us to estimate the error in our calculations. 

In the case of the solver, not only do we want it to converge to a solution, but we want it to be a correct solution -- that is, one that satisfies the Hamiltonian and momentum constraints. In the continuum limit, the four constraints should be exactly zero. This allows us to perform a convergence test using only two resolutions: low res (LR) and high res (HR). 

It is important to remember that just seeing that the constraint violation is "small" is not sufficient to verify that the solver is working correctly - it needs to decrease at the right rate to be sure that the error comes from the finite derivative approximations and not other sources (e.g. code bugs).

### To perform a convergence test 

Given that the constraints tend to zero in the continuum limit, this means you need only obtain solutions at two different resolutions. Ideally you want the difference in resolution between the two solutions to be the same at every point on the grid, but this can be tricky with AMR. Normally the best you can do is toggle the tagging criteria such that each refinement level covers roughly the same area, as you do when convergence testing during the evolution (see [convergence testing](https://github.com/GRTLCollaboration/GRChombo/wiki/Convergence-testing) for the evolution code). Since the initial data code is relatively cheap to run, you should be able to double the resolution (by doubling the `N` values) between the two runs. 

To have a really independent check of the data, it is best to input the final initial data file into GRChombo to obtain the t=0 constraint data (make sure you include "Mom" and "Ham" as output variables in the parameter script!). 

You can then test the local convergence of your initial data by taking a lineout of the data and plotting it at two resolutions

$\frac{\epsilon_{\mathrm{low}}}{\epsilon_{\mathrm{high}}} = \Big(\frac{\Delta_{\mathrm{low}}}{\Delta_{\mathrm{high}}}\Big)^n $

where $\epsilon$ is the value of the constraint at that point, $\Delta$ is the resolution and $n=2$ is the expected convergence factor for the solver (2nd order). It is standard procedure to perform this local convergence test along one (or several) lines through your grid. 

In the output file `Ham_and_Mom_error.txt` you can find the norm of the relative error of the Hamiltonian and momentum constraints for each iteration of the solver. Although this is indicative of the reduction in constraint errors as the solver progresses, **it is highly important that you also check the convergence of the final output as above**. That is, you should confirm that the solution shows the expected 2nd order convergence as you increase the resolution. 

## TODO: include plot + scripts

 