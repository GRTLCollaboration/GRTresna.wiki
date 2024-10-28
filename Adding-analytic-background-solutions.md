In principle we are free to include non trivial solutions for the transverse traceless parts of the extrinsic curvature $A_{ij}$.

In the current version of the code we include Bowen York data (see below), but we have made it possible to extend or replace this with other solutions. In particular one could implement large perturbations that in the small amplitude limit would be gravitational wave-like data, as has been done previously in cosmological scenarios in [this paper](https://inspirehep.net/literature/2612925) and [this one](https://inspirehep.net/literature/1644318).

### Bowen York data

[Bowen and York](https://inspirehep.net/literature/163193) found the following closed form solutions to the Momentum constraint equation:
\begin{equation}
\partial^j\partial_j W^i + \frac{1}{3}\partial^i\partial_j W^j = 0
\,
\end{equation}
in the case in which the metric is conformally flat and $K=$constant
For a boosted BH
\begin{equation}
W^i = -\frac{1}{4r}\left(7\mathcal{P}^i+l^i l_j\mathcal{P}^j\right)
\,,
\end{equation}
where $l^i=x^i/r$ is the unit (coordinate) vector pointing radially outwards from the black hole and $\mathcal{P}^i$ is the linear momentum of the black hole.
For a spinning BH
\begin{equation}
W^i = \frac{1}{r^2}\epsilon^{ijk} l_j \mathcal{S}_k
\,,
\end{equation}
where $\epsilon_{ijk}$ is the completely antisymmetric Levi-Civita tensor in three dimensions and $\mathcal{S}^i$ is the angular momentum of the black hole. Given the linearity of the momentum constraints, we can obtain the boosted and rotating black hole solution by adding the two solutions. If non constant $K$ and $S_i$ sources are added, we solve for their corrections in the momentum constraints and simply add these (that is, there is no need to explicitly include these Bowen-York parts of the TT extrinsic curvature when solving the momentum constraints).

One then reconstructs the longitudinal part of the traceless extrinsic curvature tensor via
\begin{equation}
\bar{A}^{ij}_\mathrm{L} = \frac{3}{2r^2}\left[n^i\mathcal{P}^j + n^j\mathcal{P}^i +n_k\mathcal{P}^k\left(n^in^j-\delta^{ij}\right)\right]
- \frac{3}{r^3}\left(\epsilon_{ilk}n_j + \epsilon_{jlk}n_i\right)n^l \mathcal{S}^k
\,.
\end{equation}

For such boosted and/or rotating black holes, the data will no longer solve the Hamiltonian constraint and one needs to numerically solve that with the full $A_{ij}$ solutions as the source
\begin{equation}
\bar{D}^2\psi  + \frac{1}{8}\psi^{-7} \bar{A}_{ij}\bar{A}^{ij} = 0
\,.
\end{equation}