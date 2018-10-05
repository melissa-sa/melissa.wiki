![MELISSA-logo](https://melissa-sa.github.io/src/Logotype_MELISSA/Logo_MELISSA_Couleur.png)

# Modular External Library for In Situ Sensitivity Analysis

## Overview

Melissa is an in transit solution for large scale sensitivity analysis.
It implements iterative algorithms to compute spatio-temporal statistic fields over results of large scale sensitivity studies. Melissa is built around two key concepts: iterative statistics algorithms and asynchronous client/server model for data transfer. Simulation outputs are never stored on disc. They are sent by the simulations to a parallel server, which agregate them to the statistic fields in an iterative fashion, and then trow them away. This allows to compute statistics maps on every mesh element for every timestep on a full scale study.
Large sensitivity studies

Computer simulation is undoubtedly a fundamental question in modern engineering. Whatever the purpose of a study, computer models help the analysts to forecast the behavior of the system under investigation in conditions that cannot be reproduced in physical experiments (e.g. accidental scenarios), or when physical experiments are theoretically possible but at a very high cost. To improve and have a better hold on these tools, it is crucial to be able to analyze them under the scopes of sensitivity and uncertainty analysis. In particular, global sensitivity analysis aims at identifying the most influential parameters for a given output of the computer model and at evaluating the effect of uncertainty in each uncertain input variable on model output. Based on a probabilistic framework, it consists in evaluating the computer model on a large size statistical sample of model inputs, then analyzing all the results (the model outputs) with specific statistical tools.

Sensitivity analysis for large scale numerical systems that simulate complex spatial and temporal evolutions remains very challenging. Such studies can be rather complicated with numerical models computing the evolution in time with tens of variables on thousands or millions of grid points, systems coupling several models, prediction systems using not only one model but also observations through, for instance, data assimilation techniques.

Multiple simulation runs (sometimes several thousand) are required to compute sound statistics for global sensitivity analysis. Current practice consists in running all the necessary instances with different set of input parameters, store the results to disk, often called ensemble data, to later read them back from disk to compute the required statistics. The amount of storage needed may quickly become overwhelming, with the associated long read time that makes statistic computing time consuming. To avoid this pitfall, scientists reduce their study size by running low resolution simulations or down-sampling output data in space and time. Today terascale and tomorrow exascale machines offer compute capabilities that would enable large scale sensitivity studies. But they are unfortunately not feasible due to this storage issue.

Novel approaches are required. In situ and in transit processing emerged as a solution to perform data analysis starting as soon as the results are available in the memory of the simulation. The goal is to reduce the data to store to disk and to avoid the time penalty to write and then read back the raw data set as required by the classical postmortem analysis approach. Melissa has been developed to drastically reduce the storage needs for sensitivity analysis.

## Melissa Workflow

![Melissa workflow on a cluster](https://melissa-sa.github.io/src/workflow.png)

Melissa relies on a client/server architecture, composed of three main modules:

* Melissa Server: an independent parallel executable. It receives data from the simulations, updates iterative statistics as soon as possible, then trow data away.
* Melissa API: a shared library to be linked within the simulation code. It forwards simulation data to Melissa Server. The simulations of the sensitivity analysis become the clients of Melissa Server.
* Melissa Launcher: A Python script in charge of generating and driving the whole global sensitivity analysis.



