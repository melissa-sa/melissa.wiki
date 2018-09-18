# Introduction

The principle of a global sensitivity analysis is to run a large number of simulations with varying input parameter sets. The key to enable large scale sensitivity analysis is to process the data in-situ and iteratively.
On a cluster, all the simulations from a ensemble study run on their own independent jobs. These simulations can run in any order, asynchronously: they are all independents. In an in-situ sensitivity analysis, the main difference is during the I/O phase. the simulations must send their data to an external server instead of writing them on the filesystem. This server will then use the data to update a set of ubiquitous statistics in an iterative fashion, and discard the data. This server must run during the entire simulation campaign, on its own job. To be able to handle such a study, one need a tool to manage the whole process of generating the study, running the simulations, and controlling the progress of the campaign.

Melissa propose a three tier architecture, and is based on this client/server model.

* Melissa Server: an independent parallel executable. It receives data from the simulations, updates iterative  statistics as soon as possible, then discard the processed data.
* Melissa API: a shared library to be linked within the numerical simulation solver. It forwards simulation data to Melissa Server.
* Melissa Launcher: A manager in charge of generating and overseeing the whole global sensitivity study.

Melissa can be used within a C or Fortran code, with or without MPI. In this tutorial, we will focus on C with MPI. Basic knowledge of C, Python and MPI is expected, as well as the usage of a cluster with a batch scheduler.

We will learn below how to use Melissa, from the instrumentation of the numerical solver to the management of a sensitivity analysis through a very simple example.

# Melissa API

Melissa API is a shared library composed of three functions, to be integrated in the solver. They are the link between the simulations (clients) and the server. The three functions are as simple as:

* melissa_init
* melissa_send
* melissa_finalize

In order to use these functions, you have to link melissa_api.so and include melissa_api.h to your solver.


    #include <melissa_api.h>

We will now explain how to use each one of these functions.        

## melissa_init

This function must be called once for every scalar field to send to Melissa Server. The field names have to be declared in the launcher option file, as we will see later. A scalar field is an array of doubles. It is the simulation result at a given timestep without any other metadata (in particular, without mesh).

Prototype:

    void melissa_init(const char *field_name,
                      const int  *local_vect_size,
                      const int  *comm_size,
                      const int  *rank,
                      const int  *simu_id,
                      MPI_Comm   *comm,
                      const int  *coupling);
        

variables:

* vect_size: the size of the local result vector
* comm_size: the size of the local MPI communicator
* rank: the process rank in the local MPI communicator
* simu_id: the ID of the simulation in the study. This number is given by Melissa Launcher.
* comm: the local MPI communicator
* coupling: The way of coupling simulations in Sobol' groups. Macro defined by Melissa:
    * MELISSA_COUPLING_ZMQ: Coupling with ZeroMQ
    * MELISSA_COUPLING_MPI: Coupling with MPI. Simulation code must suport MPMD mode.
    * MELISSA_COUPLING_FLOWVR: Coupling with FlowVR. FlowVR must be installed.
    * MELISSA_COUPLING_DEFAULT: Coupling with the default method (ZeroMQ for now).

## melissa_send

This function must be called at each time step that needs to be sent to Melissa Server, for each field. It can replace the I/O phase of the code. The field name is used by Melissa to identify the field, and must be declared in the launcher option file. If a field name not declared in the launcher is passed, Melissa will ignore the field. Melissa guaranties to keep the order of the cells (the array of double) and the order of the calls (in the form of timestamps), and it is up to the user to map them to the mesh and to the timesteps afterwards.

Prototype:

    void melissa_send(const char *field_name,
                      double     *send_vect);
        

variables:

* field_name: the name of the field sent
* send_vect: the vector to send to Melissa Server

## melissa_finalize

This function terminates the Melissa environment.
It must be called only once, at the end of the solver, before MPI_Finalize.

Prototype:

    void melissa_finalize();

# Melissa Launcher

Once the simulation is instrumented, Melissa Launcher needs to know how to handle the simulation jobs.
This is done by giving the launcher some functions and variables through a python file. The file must be called options.py. A empty template of this file is provided in share/launcher/options.py. The options suported by Melissa are predefined in this file. The user must copy this file and modify it to meet his needs. There are four sets of variables to define, as dictionaries.

* STUDY_OPTIONS: sets the parameters of your sensitivity study. They will be used by the launcher to generate its internal structures for the study management.
* MELISSA_STATS: are used to activate (or not) the iterative statistics.
* USER_FUNCTIONS: are pointers to user defined functions, used by the launcher. Some of them are optional, others are mandatory. We will describe these functions in this section.

Note that you can add fields to the option dictionaries, and they can be used in the user defined functions.

## Functions

Melissa Launcher needs the mandatory functions to be defined. Otherwise, it will return without runing the study. The optional functions are ignored if they are not defined by the user.
Note that the launcher sees simulations as "groups". In the case of classical statistics (i.e. not Sobol' indices), one group corresponds to one simulation. When Sobol' indices are required, simulations have to be launched by group, in the same job allocation.

    USER_FUNCTIONS['create_study'] (optional)

This function is called only once, before starting the study. It is called from the directory set in STUDY_OPTIONS['working_directory']

You can use this function to create a folder tree, copy files, compile code, etc.

    USER_FUNCTIONS['draw_parameter_set'] (mandatory):

This function is used by Melissa launcher to draw simulations parameter sets. it must return a Numpy array of floats of the size STUDY_OPTIONS['nb_parameters']

    USER_FUNCTIONS['create_group'] (optional):

This function is called once for each group in the study, before launching the study. Its behavior is the same as USER_FUNCTIONS['create_study'].

    USER_FUNCTIONS['launch_server'] (mandatory):

After every simulation, group and parameter set is defined, Melissa Launcher uses this function to launch Melissa Server. The function takes a Server object for argument, and needs to set the server job ID in server.job_id. On a cluster the job ID is given by the batch scheduller. In your local machine, you can use the process ID. The server command line options are in server.cmd_opt, you should not modify it.

    An example for a Slurm cluster:


      import subprocess

      def launch_server(server):
          os.chdir(STUDY_OPTIONS['working_directory'])
          
          # create a job script
          fichier=open("run_server.sh", "w")
          contenu  = "#!/bin/bash \n"
          contenu  = "# Example with Slurm \n"
          contenu += "#SBATCH -N 4 \n"
          contenu += "#SBATCH --job-name=Melissa_server \n"
          contenu += "mkdir stats${SLURM_JOB_ID}.resu \n"
          contenu += "cd stats${SLURM_JOB_ID}.resu \n"
          contenu += "mpirun "+server.path+"/server "+server.cmd_opt+" & \n"
          contenu += "wait %1 \n"
          contenu += "cd "+workdir+" \n"
          fichier.write(contenu)
          fichier.close()
          
          # run the job script
          proc = subprocess.Popen('sbatch "./run_server.sh"',
                                  stdout=subprocess.PIPE,
                                  stderr=subprocess.PIPE,
                                  shell=True,
                                  universal_newlines=True)
                                  
          # get the job ID
          (out, err) = proc.communicate()
          server.job_id = out.split()[-1]

      USER_FUNCTIONS['launch_server'] = launch_server
            

    USER_FUNCTIONS['launch_group'] (mandatory):

    This function is used to launch simulations. The function takes a Group object for argument, and needs to set the group job ID in group.job_id. On a cluster the job ID is given by the batch scheduller. In your local machine, you can use the process ID. You have to copy the file called "server_name.txt" from the directory STUDY_OPTIONS['working_directory'] to the location where the simulations will run. The simulations will read it to retrieve the server node name in order to contact it.

    USER_FUNCTIONS['check_server_job'] (mandatory):

    This function is called while the server is running. It checks the job's status in the scope of the fault tolerance mechanism. It takes a Job object for argument, and needs to set job.job_status to 1 if the job is still running, an to 2 otherwhise. A Server object inherites from Job, and the job ID is in job.job_id.

    USER_FUNCTIONS['check_group_job'] (mandatory):

    This function is called while a simulation is running. It checks the job's status in the scope of the fault tolerance mechanism. It takes a Job object for argument, and needs to set job.job_status to 1 if the job is still running, an to 2 otherwhise. A Simulation object inherites from Job, and the job ID is in job.job_id.

    USER_FUNCTIONS['cancel_job'] (mandatory):

    This function is called by the launcher when a job have to be canceled. It takes a Job object for argument, and kills it. The job ID is defined in job.job_id.
    An example with a Slurm job:


      import os
      
      def cancel_job(job):
          os.system('scancel '+job.job_id)
          
      USER_FUNCTIONS['cancel_job'] = cancel_job
            

    USER_FUNCTIONS['restart_server'] (optional):

    This function have the same behavior as USER_FUNCTIONS['launch_server']. It is used to reboot the server in the case of a fault. If it is not defined, Melissa Launcher uses the launch_server function by default.

    USER_FUNCTIONS['restart_group'] (optional):

    This function have the same behavior as USER_FUNCTIONS['launch_group']. It is used to reboot a simulation group in the case of a fault. If it is not defined, Melissa Launcher uses the USER_FUNCTIONS['launch_group'] function by default.

    USER_FUNCTIONS['check_scheduler_load'] (optional):

    Melissa Launcher calls this function right before launching each simulation job. If it returns False, the launcher will not launch the simulation. Instead, il will wait one second, check the fault tolerance mechanism, and then retry until this function returns True.

    USER_FUNCTIONS['postprocessing'] (optional):

    This function is called once at the end of the study. It does nothing by default.

    USER_FUNCTIONS['finalize'] (optional):

    The same as USER_FUNCTIONS['postprocessing']. 

Step-by-step example

In this section, we will use a heat equation solver, available in the examples folder of melissa installation. You will find the code in install/share/examples/heat_example/src. The original solver is in the heat_base.c file. We will now edit and instrument this file step-by-step, in order to use it in the Melissa Framework. The final result must look like heat.c, the "final" version of the solver. The corresponding final options.py file is in the install/share/examples/heat_example directory. If you did the "testing" part of the Getting Started, you already ran it on your machine.
Solver Instrumentation

To use the Melissa functions, we first have to include melissa_api.h at the begining of the code.


  #include <melissa_api.h>
        

Before calling Melissa functions in the code, we have to define a way to pass the simulation ID to the solver. Melissa Server will need it to identify which simulation sent the data.
The simulation ID is generated by the launcher, and available in the simu_id atribute of the Group object (for example group.simu_id) in the python file options.py. In our case, we will pass that parameter to the simulation by adding arguments to the command line. We will see later how to handle it in the python side in more detail.
We store the simulation ID as an integer.

In the case of Sobol' indices computation, we must also define the way simulations are connected inside a group. Melissa API provides some macros to pass the information to the melissa_init function. We could hard-code it in the solver, but in this example we will pass it by command line, as an integer, like the simulation ID. We will describe later the possible values of this parameter.

The solver can take from one to five input parameters, stored in five doubles, so the code to get the input parameters should look like this:


  int simu_id  = 0;
  int coupling = MELISSA_COUPLING_DEFAULT;
  double param[5];

  if (argc < 4)
  {
      fprintf (stderr, "Missing parameter");
      return -1;
  }
  simu_id = (int)strtol(argv[1], NULL, 10);  // simulation ID
  coupling = (int)strtol(argv[2], NULL, 10); // coupling parameter

  for (n=0; n<5; n++)
  {
    param[n] = 0;
    if (argc > n+3)
    {
       param[n] = strtod(argv[n+3], NULL);
    }
  }
        

In general, if all the simulations in a Sobol' group can easily be launched in a single MPMD MPI call, we can use the "MELISSA_COUPLING_MPI" coupling mechanism. Links between simulations will be MPI communications in that case. Otherwise, if the simulation relies on MPI_COMM_WORLD for MPI routines or is not MPI at all, simulations have to be connected via ZeroMQ. This is the default coupling mechanism, called "MELISSA_COUPLING_ZMQ".
A third coupling mechanism is also available if you have the FlowVR software installed in your environment. It is called "MELISSA_COUPLING_FLOWVR", and we will not use it in this example.
In the heat solver, we can easily split MPI communicator, so we will use "MELISSA_COUPLING_MPI". Split MPI_COMM_WORLD by simulation in the simulation group:


  int *appnum, info;
  MPI_Comm_get_attr(MPI_COMM_WORLD, MPI_APPNUM, &appnum, &info);
  MPI_Comm_split(MPI_COMM_WORLD, *appnum, me, &comm);
        

We also need to give a "name" to the computed field. It must be the same name you will put in STUDY_OPTIONS['field_names'].


  char *field_name = "heat1";
        

The first Melissa function can be called before the main for loop. It has to be called exactly once by process and by field. For Fortran compatibility, we have to pass the arguments by reference. It takes seven arguments:

    field_name: the unique name of the field to send
    vect_size: the size of the local result vector
    np: the size of the local MPI communicator
    me: the process rank in the local MPI communicator
    simu_id: the ID of the simulation in the study
    comm: the local MPI communicator
    coupling: the coupling variable


  melissa_init(field_name, &vect_size, &np, &me, &simu_id, &comm, &coupling);
        

Inside the main loop, the result vector is updated by the conjgrad function. Send this updated vector to Melissa Server by calling melissa_send right after the conjgrad function. This function takes six arguments:

    n: the current iteration number
    field_name: the name of the field sent
    u: the vector to send to Melissa Server
    me: the process rank in the local MPI communicator
    simu_id: the ID of the simulation in the study


  conjgrad (&a[0], &f[0], &u[0], &nx, &ny, &epsilon, &i1, &in, &np,
            &me, &next, &previous, &fcomm);
  melissa_send (&n, field_name, u, &me, &simu_id);
        

After the main loop, call melissa_finalize to free Melissa structures and disconnect the simulations from the server. This function does not take any argument.


  melissa_finalize();
        

Link the code to the melissa_api library, and compile it.

Launcher options

In this section, we will use the options_base.py file available in install/share/examples/heat_example. At the end, we should obtain something close to the reference option.py file present in the same directory.
as described in the Melissa Launcher section, this file must contain all the material needed by the launcher to handle the study.

First, define all the values of the dictionaries STUDY_OPTIONS and MELISSA_STATS. Then, we will define at least the mandatory user functions.

The first one is USER_FUNCTIONS['draw_parameter_set']. It must return a Numpy array of parameter, of size STUDY_OPTIONS['nb_parameters']. It is used to draw the parameter sets of the simulations.

The second one is USER_FUNCTIONS['launch_server']. It takes a server object as an argument, ans must set a job ID in the job_id attribute of this object. The server object has two most useful attributes, set by Melissa Launcher:

    path: the path to the Melissa Server executable
    cmd_opt: the command line options to passs to Melissa Server.

On a cluster, you will call the batch script to launch the server. In that case, you will need to set the command in your script, call it from this function, and get the job ID.
In your local machine, the job ID would be the PID of the main process. It should look like that:


  def launch_server(server):
      server.job_id = subprocess.Popen(('mpirun ' +
                                        server.path +
                                        '/melissa_server ' +
                                        server.cmd_opt +
                                        ' &').split()).pid
        

The next function to define is USER_FUNCTIONS['launch_group']. It is used to launch simulations (or groups of simulatioin the case of Sobol' indices computation). It takes a group object as argument, and must set the job ID of the simulation (or group of simulations) in the attribute job_id of the group object. This object has three important attributes:

    simu_id
    rank
    param_set

We distinguish two kinds of groups:

    Single simulation group (general case): Every simulation has its own job. In this case, simu_id and rank are equivalents, and param_set is a numpy array of size STUDY_OPTIONS['nb_parameters'].
    Sobol group: In the case of Sobol' indices computation, all the simulations of a Sobol' group must be in the same job. In that case, simu_id is a list of the simulation IDs inside the Sobol' group (the ones you will pass to melissa_init), and rank is the ID of the group. param_set is a list of size STUDY_OPTIONS['nb_parameters'] + 2 of numpy arrays of size STUDY_OPTIONS['nb_parameters'], corresponding to the n+2 sets of n parameters of the n+2 simulations of the Sobol' group.

Once we have set the job IDs of our jobs, we can use it to define the fault tolerance functions. In our case, we will use the same function for the server and the simulations. It takes a Job object as argument, and sets its status attribute to 0 if it is waiting to be scheduled, 1 if it is currently running, or 2 if it is not running anymore. In your local machine, a job will never be have a 0 status, because it is launched immediately when USER_FUNCTIONS['launch_group'] is called.

USER_FUNCTIONS['cancel_job'] kills a given job. It takes a Job object in argument, and uses its attribute job_id to kill or cancel it. It does not return anything.

Examples of all theses functions can be found in the file install/share/examples/heat_example/scripts/options_local.py. Remember that your option file must be called options.py.
Run the study

To run a study with the heat equation solver, call the launcher with the path to your options.py file:


  melissa_launcher .
        

The results will be in the directory STATS, in files of the form: <field_name>_<stat>.<time_stamp>
For example, the variance of the field "heat" at the first timestep whould be: heat_variance.001