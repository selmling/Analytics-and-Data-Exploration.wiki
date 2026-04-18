## Connect to the cluster

SSH into the cluster:

```bash
ssh NETID@della.princeton.edu
```

Check your home directory contents:

```bash
cd ~
ls
```

## Clone and update repositories

Clone a GitHub repo onto the cluster with SSH:

```bash
cd ~
git clone git@github.com:USERNAME/REPO.git
```

## Copy files between your laptop and the cluster

Copy one file from your local machine to the cluster:

```bash
scp /full/local/path/file.csv NETID@della.princeton.edu:/home/NETID/REPO/data/
```

Copy a whole directory to the cluster:

```bash
scp -r /full/local/path/data_dir NETID@della.princeton.edu:/home/NETID/REPO/
```

Download one file from the cluster to your local machine:

```bash
scp NETID@della.princeton.edu:/home/NETID/REPO/figures/output.pdf /full/local/path/
```

Copy a missing data file into a repo on the cluster:

```bash
scp /full/local/path/laugh_turn_dat.csv NETID@della.princeton.edu:/home/NETID/REPO/data/
```

## Load R on a Red Hat cluster

See what R versions are available:

```bash
module avail R
```

Load R:

```bash
module purge
module load R/4.5.1
```

Check that R is working:

```bash
Rscript -e 'sessionInfo()'
```

## Create a personal R package library

Create a user library for packages:

```bash
mkdir -p ~/R/x86_64-redhat-linux-gnu-library/4.5
```

Install commonly used R packages:

```bash
R_LIBS_USER=~/R/x86_64-redhat-linux-gnu-library/4.5 Rscript -e 'install.packages(c("tidyverse","lme4","lmerTest","broom.mixed","furrr","future","progressr","here","cowplot","kableExtra"), repos="https://cloud.r-project.org")'
```

Test that the packages load:

```bash
R_LIBS_USER=~/R/x86_64-redhat-linux-gnu-library/4.5 Rscript -e 'library(tidyverse); library(lme4); library(lmerTest); library(broom.mixed); library(furrr); library(future); library(progressr); library(here); library(cowplot); library(kableExtra); cat("ok\n")'
```

Install one missing package:

```bash
R_LIBS_USER=~/R/x86_64-redhat-linux-gnu-library/4.5 Rscript -e 'install.packages("broom.mixed", repos="https://cloud.r-project.org")'
```

## Example Slurm script for an R job

Create a file called `run_analysis.slurm`:

```bash
#!/bin/bash
#SBATCH --job-name=my_r_job
#SBATCH --time=24:00:00
#SBATCH --mem=64G
#SBATCH --cpus-per-task=8
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=YOUR_EMAIL@princeton.edu

export PS1=""

set -eo pipefail

module purge
module load R/4.5.1
module load anaconda3/2025.6

set -u

REPO_DIR="$HOME/REPO"

cd "${REPO_DIR}"

R_LIBS_USER=~/R/x86_64-redhat-linux-gnu-library/4.5 \
Rscript analyses/analysis_2/your_r_script.R
```

## Submit and monitor Slurm jobs

Submit a job:

```bash
sbatch run_analysis.slurm
```

Watch your queue live:

```bash
watch -n 5 squeue -u NETID
```

Check your queue once:

```bash
squeue -u NETID
```

Cancel a job:

```bash
scancel JOBID
```

Check job efficiency after it finishes:

```bash
seff JOBID
```

## Inspect job logs

Print the Slurm output log:

```bash
cat slurm-JOBID.out
```

Follow the log live:

```bash
tail -f slurm-JOBID.out
```

## Common cluster errors

If you see `PS1: unbound variable`, use this pattern in your Slurm script:

```bash
export PS1=""
set -eo pipefail
module purge
module load R/4.5.1
set -u
```

If R says a package is missing, install it into your user library:

```bash
R_LIBS_USER=~/R/x86_64-redhat-linux-gnu-library/4.5 Rscript -e 'install.packages("broom.mixed", repos="https://cloud.r-project.org")'
```

## Useful repo and file commands

Bundle outputs for download:

```bash
tar -czvf results_outputs.tgz figures/ analyses/analysis_2/output_dir/
```

## Typical workflow for running an R project on a cluster

Clone the repo:

```bash
cd ~
git clone git@github.com:USERNAME/REPO.git
```

Enter the repo and install packages:

```bash
cd ~/REPO
module purge
module load R/4.5.1
mkdir -p ~/R/x86_64-redhat-linux-gnu-library/4.5
R_LIBS_USER=~/R/x86_64-redhat-linux-gnu-library/4.5 Rscript -e 'install.packages(c("tidyverse","lme4"), repos="https://cloud.r-project.org")'
```

Submit the job:

```bash
sbatch run_analysis.slurm
```

Watch the queue:

```bash
watch -n 5 squeue -u NETID
```

## Good sanity checks before a long run

Check your R and module setup:

```bash
module purge
module load R/4.5.1
Rscript -e 'sessionInfo()'
```

Check repo status:

```bash
cd ~/REPO
git status
git log --oneline -3
```

Check that required input files exist:

```bash
ls ~/REPO/data
```
