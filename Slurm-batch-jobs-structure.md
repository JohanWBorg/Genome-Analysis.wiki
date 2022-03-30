\#!/bin/bash -l

\#SBATCH -A uppmax2022-2-10<br/>
\#SBATCH -M snowy<\br>
\#SBATCH -p core<br/>
\#SBATCH -n _number of cores_<br/>
\#SBATCH -t HH:MM:SS<br/>
\#SBATCH -J batch_job<br/>
\#SBATCH -o batch_job.output<br/> 
\#SBATCH -e batch_job.output<br/>
\#SBATCH --mail-user email adress<br/>
\#SBATCH --mail-type=END,FAIL<br/>

code to be run

exit 0