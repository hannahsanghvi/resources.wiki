Using Columbia's HPC

[Ginsburg HPC Cluster User Guide](https://confluence.columbia.edu/confluence/display/rcs/Ginsburg+HPC+Cluster+User+Documentation)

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
    OUTPUT_DIR="/burg/home/xx2416/wbg_tmax_census_tract/output/"

    # Command to execute R code using srun
    srun Rscript name_of_Rscript.R > ${OUTPUT_DIR}/routput_${TIMESTAMP} 2>&1

## Job Submission
If this script is saved as helloworld.sh you can submit it to the cluster with:

    $ sbatch helloworld.sh

This job will create one output file name slurm-####.out, where the #'s will be replaced by the job ID assigned by Slurm. If all goes well the file will contain the words "Hello World" and the current date and time.

See the [Slurm Quick Start Guide](http://slurm.schedmd.com/quickstart.html) for a more in-depth introduction on using the Slurm scheduler.

## Tips in operating the Slrum

