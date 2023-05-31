In general you should start with an example hybrid MPI/OpenMP jobscript from your cluster documentation, and adapt it for your GRChombo run.

However, some example jobs for systems we use are collected here - to be copied at your own risk!

### CSD3 (Icelakes)
```bash
#!/bin/bash

#! Name of the job:
#SBATCH -J job_name
#! Which project should be charged:
#SBATCH -A project_name (in the form dirac-dpxxx-cpu or gpu)
#! Which partition should be used:
#SBATCH -p icelake-himem
#! How many whole nodes should be allocated?
#SBATCH --nodes=6
#! How many tasks per node
#SBATCH --ntasks-per-node=38
#! How many cores per task
#SBATCH -c 2
#! How much wallclock time will be required?
#SBATCH --time=36:00:00
#! What types of email messages do you wish to receive?
#SBATCH --mail-type=all
#SBATCH --error=err.out
#! Uncomment this to prevent the job from being requeued (e.g. if
#! interrupted by node failure or system downtime):
##SBATCH --no-requeue
#! sbatch directives end here (put any additional directives above this line)
#! Notes:
#! Charging is determined by cpu number*walltime.
#! Number of nodes and tasks per node allocated by SLURM (do not change):
numnodes=$SLURM_JOB_NUM_NODES
numtasks=$SLURM_NTASKS
mpi_tasks_per_node=$SLURM_NTASKS_PER_NODE
#! ############################################################
#! Modify the settings below to specify the application's environment, location 
#! and launch method:

#! Optionally modify the environment seen by the application
#! (note that SLURM reproduces the environment at submission irrespective of ~/.bashrc):
. /etc/profile.d/modules.sh                # Leave this line (enables the module command)
module purge                               # Removes all modules still loaded
module load rhel8/default-icl              # REQUIRED - loads the basic environment

#! Insert additional module load commands after this line if needed:
module load hdf5/mpi/intel/2019.3/1.10.5

#! Full path to application executable: 
application="path_to_executable"

#! Run options for the application:
options="params.txt"

#! Work directory (i.e. where the job will run):
workdir="$SLURM_SUBMIT_DIR"  # The value of SLURM_SUBMIT_DIR sets workdir to the directory
                             # in which sbatch is run.

#! Are you using OpenMP (NB this is unrelated to OpenMPI)? If so increase this
#! safe value to no more than 56:
export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK
export OMP_PROC_BIND=true
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/usr/local/Cluster-Apps/intel/2020.4/compilers_and_libraries_2020.4.304/linux/mkl/lib/intel64_lin/"

#! Number of MPI tasks to be started by the application per node and in total (do not change):
np=$[${numnodes}*${mpi_tasks_per_node}]

#! The following variables define a sensible pinning strategy for Intel MPI tasks -
#! this should be suitable for both pure MPI and hybrid MPI/OpenMP jobs:
#export I_MPI_PIN_DOMAIN=omp:compact # Domains are $OMP_NUM_THREADS cores in size
#export I_MPI_PIN_ORDER=compact # Adjacent domains have minimal sharing of caches/sockets
#! Notes:
#! 1. These variables influence Intel MPI only.
#! 2. Domains are non-overlapping sets of cores which map 1-1 to MPI tasks.
#! 3. I_MPI_PIN_PROCESSOR_LIST is ignored if I_MPI_PIN_DOMAIN is set.
#! 4. If MPI tasks perform better when sharing caches/sockets, try I_MPI_PIN_ORDER=compact.

#! Uncomment one choice for CMD below (add mpirun/mpiexec options if necessary):

#! Choose this for a MPI code (possibly using OpenMP) using Intel MPI.
CMD="srun -K --distribution=block:block $application $options"
#CMD="mpirun -ppn $mpi_tasks_per_node -np $np $application $options"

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

module list

echo -e "\nnumtasks=$numtasks, numnodes=$numnodes, mpi_tasks_per_node=$mpi_tasks_per_node (OMP_NUM_THREADS=$OMP_NUM_THREADS)"

echo -e "\nExecuting command:\n==================\n$CMD\n"

eval $CMD

```

### Dial3
```bash
#!/bin/bash -l

#SBATCH --job-name=job_name
#SBATCH -o output%j
#SBATCH -e error%j
#SBATCH -p slurm
#SBATCH -A project_name
#SBATCH -p slurm

# Number of nodes
#SBATCH --nodes=4
# Dial3 has 128 cores per node so product of these = 128
#SBATCH --tasks-per-node=64
#SBATCH --cpus-per-task=2
#SBATCH --time=36:00:00
#SBATCH --exclusive

# turn on all mail notification
#SBATCH --mail-type=ALL
#SBATCH --mail-user=your_email

# Remove all previously loaded modules.
module purge
module load PrgEnv-cray/8.0.0
module load cray-hdf5

#=====================================
#  Only needed for new partition
#=====================================
module load ucx/1.12.0
export UCX_SHM_DEVICES=memory
export UCX_TLS=rc,xpmem,self

#=====================================
#  Only needed if using libfabrics 
#=====================================
#module use /opt/cray/modulefiles
#module load libfabric/1.10.2pre1
#export FI_PROVIDER=verbs

#export LD_LIBRARY_PATH="/home/dc-evst1/gsl/lib":$LD_LIBRARY_PATH

export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}
export OMP_PLACES=cores

echo "Running on $SLURM_JOB_NUM_NODES nodes, with $SLURM_TASKS_PER_NODE ranks, and ${OM_NUM_THREADS} threads per Rank"

#ldd ./your_executable (assuming in the same directory path as your JOBSCRIPT)
srun --distribution=block:block ./your_executable params.txt

```

### Cosma7
```bash

#!/bin/bash -l

#! How many tasks
#SBATCH --ntasks=96
#! How many CPUs per tasks should be allocated (for OpenMP threading)
#SBATCH --cpus-per-task=2
#SBATCH -J job_name
#SBATCH -o output.out
#SBATCH -e error.err
#SBATCH -p cosma7
#SBATCH -A project_name
#SBATCH --exclusive
#SBATCH -t 36:00:00
#SBATCH --mail-type=ALL                          # notifications for job done & fail
#SBATCH --mail-user=your_email

module purge
module load intel_comp/2019
module load intel_mpi/2019
module load parallel_hdf5/1.10.3

#!Print info
module list
pwd
date

#! Are you using OpenMP?
export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK

#! Number of nodes and tasks per node allocated by SLURM (do not change):
mpi_tasks_per_node=$(echo "$SLURM_TASKS_PER_NODE" | sed -e  's/^\([0-9][0-9]*\).*$/\1/')

#! Number of nodes and tasks per node allocated by SLURM (do not change):
numnodes=$SLURM_JOB_NUM_NODES
numtasks=$SLURM_NTASKS

#! Number of MPI tasks to be started by the application per node and in total (do not change):
np=$[${numnodes}*${mpi_tasks_per_node}]

#! Full path to application executable: 
application="Path_to_executable"

#! Run options for the application:
options="params.txt"

#! Work directory (i.e. where the job will run):
workdir="$SLURM_SUBMIT_DIR"

# Run the program

mpirun -ppn $mpi_tasks_per_node -np $SLURM_NTASKS $application $options

```

### Cosma8
```bash
#!/bin/bash -l

#! How many tasks
#SBATCH --ntasks=96
#! How many CPUs per tasks should be allocated (for OpenMP threading)
#SBATCH --cpus-per-task=2
#SBATCH -J job_name
#SBATCH -o output.out
#SBATCH -e error.err
#SBATCH -p cosma8
#SBATCH -A project_name
#SBATCH --exclusive
#SBATCH -t 36:00:00
#SBATCH --mail-type=ALL                          # notifications for job done & fail
#SBATCH --mail-user=your_email

module purge
module load gnu_comp/7.3.0
module load intel_comp/2022.1.2
module load compiler/2022.0.2 mkl/2022.0.2 mpi/2021.5.1
module load parallel_hdf5/1.12.0

#!Print info
module list
pwd
date

#! Are you using OpenMP?
export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK

#! Number of nodes and tasks per node allocated by SLURM (do not change):
mpi_tasks_per_node=$(echo "$SLURM_TASKS_PER_NODE" | sed -e  's/^\([0-9][0-9]*\).*$/\1/')

#! Number of nodes and tasks per node allocated by SLURM (do not change):
numnodes=$SLURM_JOB_NUM_NODES
numtasks=$SLURM_NTASKS

#! Number of MPI tasks to be started by the application per node and in total (do not change):
np=$[${numnodes}*${mpi_tasks_per_node}]

#! Full path to application executable: 
application="path_to_executable"

#! Run options for the application:
options="params.txt"

#! Work directory (i.e. where the job will run):
workdir="$SLURM_SUBMIT_DIR"

# Run the program

mpirun -ppn $mpi_tasks_per_node -np $SLURM_NTASKS $application $options

```

etc