## Cone Adaptation
This document describe current model for the outer segment membrane currents of primate cones.

### Model Architecture
The model can be mathematically characterized by a set of differential equations.
<p align="center"><img src="http://isetbio.github.io/isetbio_v0.1/cones/differential%20equations.png"> </p>

The detailed explanation for each equation and the default values for the parameters can be found [here](http://isetbio.github.io/isetbio_v0.1/cones/adaptation%20model%20-%20rieke.pdf).

### ISETBIO Implementation
In ISETBIO, the main entry for this physiological differential equation based cone adaptation model is [riekeAdapt](https://github.com/isetbio/isetbio_v0.1/blob/rieke/cones/riekeAdapt.m). It depends on three important functions: 
[riekeInit](https://github.com/isetbio_v0.1/isetbio/blob/rieke/cones/riekeInit.m), [riekeAdaptSteadyState](https://github.com/isetbio/isetbio_v0.1/blob/rieke/cones/riekeAdaptSteadyState.m) and [riekeAdaptTemporal](https://github.com/isetbio/isetbio_v0.1/blob/rieke/cones/riekeAdaptTemporal.m).

[riekeInit](https://github.com/isetbio/isetbio_v0.1/blob/rieke/cones/riekeInit.m) set up default values for all parameters used in the differential equations. [riekeAdaptSteadyState](https://github.com/isetbio/isetbio_v0.1/blob/rieke/cones/riekeAdaptSteadyState.m) computes response for a steady inputs stimulus. This function returns all intermediate state (PDE, cGMP, etc.) together with the adapted outer segment membrane currents. [riekeAdaptTemporal](https://github.com/isetbio/isetbio_v0.1/blob/rieke/cones/riekeAdaptTemporal.m) computes the temporal response for a time varying stimulus by iteratively updates the discretized differential equations (numerical solution).

### Comparison
An analytic report for script from Fred Rieke can be found [here](http://isetbio.github.io/isetbio_v0.1/cones/riekeConeAdaptation).
The comparison between ISETBIO implementations and Rieke's original script can be found [here](http://isetbio.github.io/isetbio_v0.1/cones/v_rieke/v_rieke). The disagreement is because derived formula is a little different for current computation. We will resolve this issue by discussing with Fred and compare the results with some real data.

In ISETBIO, there are some other simpler cone adaptation model implemented in [coneAdapt](https://github.com/isetbio/isetbio_v0.1/blob/rieke/cones/coneAdapt.m). Most of them are just for steady state response and we should compare and see how different they are.