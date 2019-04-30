![MELISSA-logo](https://melissa-sa.github.io/src/Logotype_MELISSA/Logo_MELISSA_Couleur.png)

# Modular External Library for In Situ Sensitivity Analysis

![Melissa workflow Overview](https://github.com/melissa-sa/melissa/wiki/Fig/melissa_framework2.png)




## Overview
Classical sensitivity analysis consists in running different  instances of the simulation with different set of input parameters, store the results to disk  to later read them back from disk to compute the required statistics. The amount of storage needed can quickly become overwhelming, with the associated long read time that makes statistic computing time consuming. To avoid this pitfall, scientists reduce their study size by running low resolution simulations or down-sampling output data in space and time. 

Melissa bypasses this limitation by avoiding intermediate file storage. Melissa   processes the data  in transit   enabling very large scale sensitivity analysis.  Melissa is built around two key concepts: iterative statistics algorithms and asynchronous client/server model for data transfer. Simulation outputs are never stored on disc. They are sent by the simulations to a parallel server, which aggregate them to the statistic fields in an iterative fashion, and then throw them away. This allows to compute oblivious statistics maps on every mesh element for every timestep on a full scale study. 

Melissa is a file avoiding, adaptive, fault tolerant and elastic framework, enabling very efficient executions on 
large scale supercomputers.  Largest runs so far involved up to 30k core, executed 80000 parallel simulations,  and  generated 288 TB of intermediate data that did not need to be stored on the file system. 

Melissa  comes with iterative algorithms for computing the average, variance and co-variance, skewness, kurtosis, max, min, threshold exceedance, quantiles and Sobol' indices, and can easily be extended with new algorithms. 



## Melissa Workflow

Melissa relies on a client/server architecture, composed of three main modules:

* Melissa Server: an independent parallel executable. It receives data from the simulations, updates iterative statistics as soon as possible, then throw data away.
* Melissa API: a shared library to be linked within the simulation code. It forwards simulation data to Melissa Server. The simulations of the sensitivity analysis become the clients of Melissa Server.
* Melissa Launcher: A Python script in charge of generating and driving the whole global sensitivity analysis.


For a more detailed presentation about Melissa concepts  and architecture refer to our [SC'17 Publication](https://hal.archives-ouvertes.fr/hal-01607479)







