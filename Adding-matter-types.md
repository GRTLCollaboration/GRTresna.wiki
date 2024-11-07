
Currently, this solver is written in a way that assumes that you are using the scalar field as the only matter type. It can be time-consuming to modify the code so that you can use another matter type (e.g. vector field or fluid). It is doable, however, especially if the CTTK or Hybrid-CTTK method is the preferred scheme for solving the constraint equations. The steps for switching to another matter type are outlined below.

ZIPENG