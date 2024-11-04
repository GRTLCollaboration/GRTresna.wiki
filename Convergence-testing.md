

MATT and JOSU

A key step in numerical simulations is performing convergence tests, and a numerical solution cannot be trusted without the computation of these. In addition, convergence tests allow us to estimate the error in our calculations. 

In the case of numerical relativity, not only we want the solver to converge to a solution, but we want it to be a correct solution -- that is, one that satisfies the Hamiltonian and momentum constraints. In this scenario, what the true, analytical solution should be: the four constraints should vanish. This allows us to perform a convergence test using only two resolutions: low res (LR) and high res (HR).

To perform a convergence test 


Given that the constraints tend to zero in the continuum limit, this means you need only obtain solutions at two different resolutions. Ideally you want the difference in resolution between the two solutions to be the same at every point on the grid, however this is of course tricky with AMR. Normally the best you can do is toggle the tagging criteria such that each refinement level covers roughly the same area, as you do when convergence testing during the evolution (see [convergence testing](https://github.com/GRTLCollaboration/GRChombo/wiki/Convergence-testing) for the evolution code). As the solver does not directly output the constraints, one then has to input the initial data into GRChombo to obtain the t=0 constraint data (make sure you include "Mom" and "Ham" as output variables in the parameter script!). You can then test the local convergence of your initial data - at each (coarse) grid point:

$\frac{\epsilon_{\mathrm{low}}}{\epsilon_{\mathrm{high}}} = \Big(\frac{\Delta_{\mathrm{low}}}{\Delta_{\mathrm{high}}}\Big)^n $

where $\epsilon$ is the value of the constraint at that point, $\Delta$ is the resolution and $n=2$ is the expected convergence factor for the solver. It is standard procedure to perform this local convergence test along one (or several) lines through your grid. 

In the output file `constraint_error.txt` you can find the norm of the relative error of the Hamiltonian and momentum constraints for each iteration of the solver. Although this is indicative of the reduction in constraint errors as the solver progresses, **it is highly important that you also check the convergence of the final output**. That is, you should confirm that the solution shows the expected 2nd order convergence as you increase the resolution. 
TODO: include plot + scripts?

 