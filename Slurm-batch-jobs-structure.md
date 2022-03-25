\#!/bin/bash -l

\#SBATCH -A uppmax2022-2-10

\#SBATCH -p core

\#SBATCH -n 4

\#SBATCH -t HH:MM:SS

\#SBATCH --mem 50GB

\#SBATCH -J batch_job

\#SBATCH -o batch_job.output 

\#SBATCH -e batch_job.output 

\#SBATCH --mail-user email adress

\#SBATCH --mail-type=END,FAIL


code to be run


exit 0