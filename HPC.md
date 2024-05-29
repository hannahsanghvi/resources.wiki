Using Columbia's HPC

[Ginsburg HPC Cluster User Guide](https://confluence.columbia.edu/confluence/display/rcs/Ginsburg+HPC+Cluster+User+Documentation)

## Registering for Ginsburg account

Please note that you are not automatically part of the Ginsburg HPC. If you want to access Ginsburg, please let Robbie know, and he will be able to cc you and write to the HPC administrator to be allowed access to Ginsburg. 

## Logging In
You will need to use SSH (Secure Shell) to access the cluster.  Windows users can use [PuTTY](http://www.columbia.edu/acis/software/putty/) or [Cygwin](http://www.cygwin.com/). MacOS users can use the built-in Terminal application or [Cyberduck](https://cyberduck.io/).

Users log in to the cluster's submit node, located at [ginsburg.rcs.columbia.edu](http://ginsburg.rcs.columbia.edu/) or use the shorter form [burg.rcs.columbia.edu](http://burg.rcs.columbia.edu/).  If logging in from a command line, type:

    $ ssh <UNI>@ginsburg.rcs.columbia.edu
    
    OR
    
    $ ssh <UNI>@burg.rcs.columbia.edu

Once prompted,  you need to provide your usual Columbia password.

## Submit Account
You must specify your account whenever you submit a job to the cluster. 

ehsmsph | Environmental Health Sciences Mailman School of Public Health
-- | --

## Submit Shell Scripts
The script will run the R script. The output will be written to a file in your current directory.

    #!/bin/bash
    # name_of_the_shellscript.sh
    # Slurm script to run R program

    #SBATCH -A ehsmsph               # Replace ACCOUNT with your group account name
    #SBATCH -J                       # The job name
    #SBATCH -p serial_requeue        # Partition to submit to
    #SBATCH -c 4                     # The number of CPU cores to use. Max 32.
    #SBATCH -t 2-12:30               # Runtime in D-HH:MM
    #SBATCH --mem-per-cpu=12G        # The memory the job will use per CPU core

    module load R/4.3.1

    # create output dir
    OUTPUT_DIR="/burg/home/path/to/your/project"

    # Command to execute R code using srun
    srun Rscript name_of_Rscript.R > ${OUTPUT_DIR}/routput_${TIMESTAMP} 2>&1

## Job Submission
If this script is saved as helloworld.sh you can submit it to the cluster with:

    $ sbatch helloworld.sh

This job will create one output file name slurm-####.out, where the #'s will be replaced by the job ID assigned by Slurm. If all goes well the file will contain the words "Hello World" and the current date and time.

See the [Slurm Quick Start Guide](http://slurm.schedmd.com/quickstart.html) for a more in-depth introduction on using the Slurm scheduler.

## Tips in operating the Slrum
### [Installing R Packages on Ginsburg](https://confluence.columbia.edu/confluence/display/rcs/Ginsburg+-+Job+Examples#GinsburgJobExamples-InstallingRPackagesonGinsburg)

### Job Arrays
Multiple copies of a job can be submitted by using a job array. The --array option can be used to specify the job indexes Slurm should apply.


--array=<indexes> | -a <indexes> | Submit a job array. | #SBATCH -a 1-4 | See below for discussion of job arrays.
-- | -- | -- | -- | --


real example in the shell script file 

    #SBATCH --array=1-100 
    #SBATCH --ntasks=20 # How many jobs to run at the same time and the total number of jobs

    # Extract the array index
    array_index=$SLURM_ARRAY_TASK_ID

We can also modify the desired index based on the setting array index, e.g.,
    
    desired_index=$((array_index + 1000))

Command to execute R code using srun

    srun Rscript /burg/home/name_of_Rscript.R $desired_index >> ${OUTPUT_DIR}/routput${desired_index} 2>&1

Or

    Rscript --vanilla name_of_Rscript.R ${SLURM_ARRAY_TASK_ID} > routput${SLURM_ARRAY_TASK_ID} 2>&1

After making this change, in your R script, you should use:

```R
args <- commandArgs(trailingOnly=TRUE)
index <- as.numeric(args[1])  # retrieve the 1st argument
```
You can also print the args to the standard output to double check

```R
cat("Arguments received:", args, "\n")
```

### Extract the failed tasks into an array
Sometimes we might face failed or incomplete tasks for certain arrays due to memory or computational competency, we can apply the code below to retrieve the failed tasks into an array

    # Step 1: Extract the failed tasks into an array
    FAILED_TASKS=($(sacct -j job_id --format=JobID,State | grep FAILED | awk 'NR % 3 == 1' | awk -F'[_]' '{print $2}' | awk '{print $1}'))
    
    # Step 2: Convert the array to a comma-separated string
    FAILED_TASKS_STR=$(IFS=,; echo "${FAILED_TASKS[*]}")

    #SBATCH --array=${FAILED_TASKS_STR}