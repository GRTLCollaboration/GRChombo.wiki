Page under construction...
------------------------

## Physical scenario

The initial conditions consist in a superposition of two boosted black holes, with initial momenta and positions chosen to give approximately 10 circular orbits before merger. 

Note that this is a realistic example but not production quality for generating BBH waveforms (one should have a larger wave zone, and better resolution at the horizon).

The initial data solves the Momentum constraint exactly but uses an approximation for low boosts to solve the Hamiltonian constraint (see Baumgarte and Shapiro, pg 73-74) which is accurate up to order P^4, where P is the momentum of the BH. One could also use the [[Initial Condition Solver | Initial Condition Solver]] if higher accuracy was required.

## Computational set up

With `max_box_size = min_box_size = 16` there will be approx 256 boxes on the finest level, so for good load balancing, one could run the example on 256 proc x 4 openMP threads = 1024 cores. On the CDS3 HPC system in Cambridge one achieves roughly 30 M/hr at t = 10M, setting OPT=HIGH (which turns off checking of assertion statements) and AVX512 vectorisation.

Here is an example jobscript for the CDS3 machine:

```bash

    #! Name of the job:
    #SBATCH -J BBHCTC
    #! Which project should be charged:
    #SBATCH -A DIRAC-DPXXX-CPU
    #! How many whole nodes should be allocated?
    #SBATCH --nodes=32
    #! How many (MPI) tasks will there be in total? (<= nodes*32)
    #! The skylake/skylake-himem nodes have 32 CPUs (cores) each.
    #SBATCH --ntasks=256
    #SBATCH --cpus-per-task=4 ##same as num threads below
    #! How much wallclock time will be required?
    #SBATCH --time=24:00:00
    #! What types of email messages do you wish to receive?
    #SBATCH --mail-type=ALL
    #SBATCH --no-requeue
    #! For 6GB per CPU, set "-p skylake"
    #SBATCH -p skylake

    #! Number of nodes and tasks per node allocated by SLURM (do not change):
    numnodes=$SLURM_JOB_NUM_NODES
    numtasks=$SLURM_NTASKS
    mpi_tasks_per_node=$(echo "$SLURM_TASKS_PER_NODE" | sed -e  's/^\([0-9][0-9]*\).*$/\1/')

    #! ############################################################
    #! Modify the settings below to specify the application's environment, location 
    #! and launch method:

    #! Optionally modify the environment seen by the application
    #! (note that SLURM reproduces the environment at submission irrespective of ~/.bashrc):
    . /etc/profile.d/modules.sh                # Leave this line (enables the module command)
    module purge                                 # Removes all modules still loaded
    module load rhel7/default-peta4            # REQUIRED - loads the basic environment

    #! Insert additional module load commands after this line if needed:
    module load intel/compilers/2017.4 intel/mkl/2017.4 intel/impi/2017.4/intel
    module load gcc/5 hdf5/impi/1.8.16

    #! Full path to application executable: 
    application="Main_BinaryBH3d.Linux.64.mpicxx.ifort.OPTHIGH.MPI.OPENMPCC.ex"
    #! Run options for the application:
    options="params.txt"

    #! Work directory (i.e. where the job will run):
    workdir="$SLURM_SUBMIT_DIR"  # The value of SLURM_SUBMIT_DIR sets workdir to the directory
                             # in which sbatch is run.

    #! Are you using OpenMP?
    #! No more than 32 (number of cores per node)
    export OMP_NUM_THREADS=4

    #! Number of MPI tasks to be started by the application per node and in total (do not change):
    np=$[${numnodes}*${mpi_tasks_per_node}]

    #! The following variables define a sensible pinning strategy for Intel MPI tasks -
    #! this should be suitable for both pure MPI and hybrid MPI/OpenMP jobs:
    export I_MPI_PIN_DOMAIN=omp:compact # Domains are $OMP_NUM_THREADS cores in size
    export I_MPI_PIN_ORDER=scatter # Adjacent domains have minimal sharing of caches/sockets

    #! Choose this for a MPI code (possibly using OpenMP) using Intel MPI.
    CMD="mpirun -ppn $mpi_tasks_per_node -np $np $application $options"

    ###############################################################
    ### You should not have to change anything below this line ####
    ###############################################################

    cd $workdir
    echo -e "Changed directory to `pwd`.\n"

    JOBID=$SLURM_JOB_ID

    echo -e "JobID: $JOBID\n======"
    echo "Time: `date`"
    echo "Running on master node: `hostname`"
    echo "Current directory: `pwd`"

    if [ "$SLURM_JOB_NODELIST" ]; then
        #! Create a machine file:
        export NODEFILE=`generate_pbs_nodefile`
        cat $NODEFILE | uniq > machine.file.$JOBID
        echo -e "\nNodes allocated:\n================"
        echo `cat machine.file.$JOBID | sed -e 's/\..*$//g'`
    fi

    echo -e "\nnumtasks=$numtasks, numnodes=$numnodes, mpi_tasks_per_node=$mpi_tasks_per_node 
    (OMP_NUM_THREADS=$OMP_NUM_THREADS)"

    echo -e "\nExecuting command:\n==================\n$CMD\n"

    eval $CMD 
```


## Checking the outputs

The most enlightening variable to look at in the outputs is chi, the conformal factor of the metric, which goes to zero at the centres of the BHs. When viewed on a slice through the centre of the grid, normal to the z axis, the black holes should be seen to inspiral and merge.

Note that achieving a circular trajectory is in general a hard problem in NR, and that simply setting the momentum to the Newtonian approximation will result in elliptic orbits even for well separated initial BHs. One must use the Post-Newtonian approximations, and then adjust the momentum manually over several iterations to achieve an initial eccentricity of less than 1%.

Congratulations - you have successfully run a GRChombo job! We suggest that you try amending some of the variables in params.txt and rerun the code to understand what they do.