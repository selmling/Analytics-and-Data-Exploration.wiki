## 1. Connect to the cluster

  SSH into the cluster:

  ssh NETID@della.princeton.edu

  Check your home directory contents:

  cd ~
  ls

  ## 2. Clone and update repositories

  Clone a GitHub repo onto the cluster with SSH:

  cd ~
  git clone git@github.com:USERNAME/REPO.git

  Update an existing repo and switch branches:

  cd ~/REPO
  git fetch origin
  git checkout branch-name
  git pull origin branch-name

  Check recent git history:

  cd ~/REPO
  git log --oneline -5

  Check whether your working tree is clean:

  cd ~/REPO
  git status

  ## 3. Copy files between your laptop and the cluster

  Copy one file from your local machine to the cluster:

  scp /full/local/path/file.csv NETID@della.princeton.edu:/home/NETID/REPO/data/

  Copy a whole directory to the cluster:

  scp -r /full/local/path/data_dir NETID@della.princeton.edu:/home/NETID/REPO/

  Download one file from the cluster to your local machine:

  scp NETID@della.princeton.edu:/home/NETID/REPO/figures/output.pdf /full/local/path/

  Copy a missing data file into a repo on the cluster:

  scp /full/local/path/laugh_turn_dat.csv NETID@della.princeton.edu:/home/NETID/REPO/data/

  ## 4. Load R on a Red Hat cluster

  See what R versions are available:

  module avail R

  Load R:

  module purge
  module load R/4.5.1

  Check that R is working:

  Rscript -e 'sessionInfo()'

  ## 5. Create a personal R package library

  Create a user library for packages:

  mkdir -p ~/R/x86_64-redhat-linux-gnu-library/4.5

  Install commonly used R packages:

  R_LIBS_USER=~/R/x86_64-redhat-linux-gnu-library/4.5 Rscript -e
  'install.packages(c("tidyverse","lme4","lmerTest","broom.mixed","furrr","future","progressr","here","cowplot","kableExtra"),
  repos="https://cloud.r-project.org")'

  Test that the packages load:

  R_LIBS_USER=~/R/x86_64-redhat-linux-gnu-library/4.5 Rscript -e 'library(tidyverse); library(lme4); library(lmerTest);
  library(broom.mixed); library(furrr); library(future); library(progressr); library(here); library(cowplot); library(kableExtra);
  cat("ok\n")'

  Install one missing package:

  R_LIBS_USER=~/R/x86_64-redhat-linux-gnu-library/4.5 Rscript -e 'install.packages("broom.mixed", repos="https://cloud.r-project.org")'

  ## 6. Example Slurm script for an R job

  Create a file called run_analysis.slurm:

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
  Rscript analyses/analysis_2/turn_taking_extension.R

  ## 7. Submit and monitor Slurm jobs

  Submit a job:

  sbatch run_analysis.slurm

  Watch your queue live:

  watch -n 5 squeue -u NETID

  Check your queue once:

  squeue -u NETID

  Cancel a job:

  scancel JOBID

  Check job efficiency after it finishes:

  seff JOBID

  ## 8. Inspect job logs

  Print the Slurm output log:

  cat slurm-JOBID.out

  Follow the log live:

  tail -f slurm-JOBID.out

  ## 9. Common cluster errors

  If you see PS1: unbound variable, use this pattern in your Slurm script:

  export PS1=""
  set -eo pipefail
  module purge
  module load R/4.5.1
  set -u

  If R says a package is missing, install it into your user library:

  R_LIBS_USER=~/R/x86_64-redhat-linux-gnu-library/4.5 Rscript -e 'install.packages("broom.mixed", repos="https://cloud.r-project.org")'

  If your script says a data file does not exist, verify the path:

  ls /home/NETID/REPO/data/laugh_turn_dat.csv

  ## 10. Useful repo and file checks

  Check that a target script exists:

  ls ~/REPO/analyses/analysis_2/turn_taking_extension.R

  Find large files in a repo:

  find ~/REPO -type f -size +100M

  Bundle outputs for download:

  tar -czvf results_outputs.tgz figures/ analyses/analysis_2/output_dir/

  ## 11. Typical workflow for running an R project on a cluster

  Clone the repo:

  cd ~
  git clone git@github.com:USERNAME/REPO.git

  Enter the repo and install packages:

  cd ~/REPO
  module purge
  module load R/4.5.1
  mkdir -p ~/R/x86_64-redhat-linux-gnu-library/4.5
  R_LIBS_USER=~/R/x86_64-redhat-linux-gnu-library/4.5 Rscript -e 'install.packages(c("tidyverse","lme4"), repos="https://cloud.r-
  project.org")'

  Submit the job:

  sbatch run_analysis.slurm

  Watch the queue:

  watch -n 5 squeue -u NETID

  ## 12. Good sanity checks before a long run

  Check your R/module setup:

  module purge
  module load R/4.5.1
  Rscript -e 'sessionInfo()'

  Check repo status:

  cd ~/REPO
  git status
  git log --oneline -3

  Check that required input files exist:

  ls ~/REPO/data

  ## 13. Common questions to ask when a job fails

  - Does the input file actually exist where the script expects it?
  - Did I load the same R module interactively and in the Slurm script?
  - Are my R packages installed in my user library?
  - Am I on the branch or commit I think I am?
  - Did the Slurm script cd into the correct repo?
  - Is the error coming from Slurm, module loading, or R itself?