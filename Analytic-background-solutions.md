In GRTresna we are free to include non trivial analytic solutions for the transverse traceless parts of the extrinsic curvature $\bar{A}_{ij}$, and to the conformal factor of the spatial metric, $\psi$, where the associated laplacians (or vector laplacians) are analytically zero and thus do not need to be included in the numerical calculation of those quantities.

In the current version of the code we include Bowen York data as an example (see below), but we have designed the code to make it possible to extend or replace this with other solutions. In particular one could implement large $A_{ij}$ perturbations that in the small amplitude limit would be gravitational wave-like data, as has been done previously in cosmological scenarios in [this paper](https://inspirehep.net/literature/2612925) and [this one](https://inspirehep.net/literature/1644318). This could be done by modifying [`Source/Core/PsiAndAijFunctions.cpp`](https://github.com/GRTLCollaboration/GRTresna/blob/main/Source/Core/PsiAndAijFunctions.cpp) appropriately to add a different analytic solution, and perhaps switching between them using an additional parameter.

### Bowen York data

This is currently implemented in the file [`Source/Core/PsiAndAijFunctions.cpp`](https://github.com/GRTLCollaboration/GRTresna/blob/main/Source/Core/PsiAndAijFunctions.cpp).

[Bowen and York](https://inspirehep.net/literature/163193) found closed form solutions to the momentum constraint equation

$`\partial^j\partial_j W^i + \frac{1}{3}\partial^i\partial_j W^j = 0 `$

in the case in which the metric is conformally flat and $K=$ constant

For a boosted BH

$` W^i = -\frac{1}{4r}\left(7\mathcal{P}^i+l^i l_j\mathcal{P}^j\right) `$

where $l^i=x^i/r$ is the unit (coordinate) vector pointing radially outwards from the black hole and $\mathcal{P}^i$ is the linear momentum of the black hole.

For a spinning BH

$` W^i = \frac{1}{r^2}\epsilon^{ijk} l_j \mathcal{S}_k `$

where $\epsilon_{ijk}$ is the completely antisymmetric Levi-Civita tensor in three dimensions and $\mathcal{S}^i$ is the angular momentum of the black hole. Given the linearity of the momentum constraints, we can obtain the boosted and rotating black hole solution by adding the two solutions. If non constant $K$ and $S_i$ sources are added, we solve for their corrections in the momentum constraints and simply add these (that is, there is no need to explicitly include these Bowen-York parts of the TT extrinsic curvature when solving the momentum constraints).

One then reconstructs the longitudinal part of the traceless extrinsic curvature tensor via

$` \bar{A}^{ij}_\mathrm{L} = \frac{3}{2r^2}\left[n^i\mathcal{P}^j + n^j\mathcal{P}^i +n_k\mathcal{P}^k\left(n^in^j-\delta^{ij}\right)\right] - \frac{3}{r^3}\left(\epsilon_{ilk}n_j + \epsilon_{jlk}n_i\right)n^l \mathcal{S}^k `$.

For such boosted and/or rotating black holes, the data will no longer solve the Hamiltonian constraint

$` \partial^2\psi  + \frac{1}{8}\psi^{-7} \bar{A}_{ij}\bar{A}^{ij} = 0 `$

and so one needs to numerically solve this with the full $A_{ij}$ solutions as the source (that is, the Bowen York terms do need to be included here, unlike in the momentum constraint).

Similarly the analytic solution for $\psi$ for which $\partial^2 \psi=0$ is included in the Hamiltonian and Momentum constraints analytically wherever the conformal factor is evaluated, but is not included when its Laplacian is calculated.