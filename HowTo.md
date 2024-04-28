# How To

Describes how to run cluster jobs (groundtruth generation or training/evaluation)

## Cluster Setup

Datasets and Outputs shall be stored at the team folder on the cluster:
1. outputs: `/cluster/courses/3dv/data/team-2/outputs` ex. `/cluster/courses/3dv/data/team-2/outputs/results/superpoint_gt_test`
2. datasets: `/cluster/courses/3dv/data/team-2` ex. `/cluster/courses/3dv/data/team-2/minidepth`

To run jobs on the cluster we setup our own rpository in our home folder:

1. clone this repo to your home folder
2. create a venv for the repo
3. activate the venv and install the packages as described in the README

## Run a job

To run a job we use the branch **cluster_setup** where the settings.py file is set to work with the cluster. It also contains a folder "cluster" where the sbatch scripts are and shall be stored.

0. Make sure the "cluster_config" branch contains the latest changes you need for the job by REBASING it on main branch!
1. In case the sbatch script is not already existing
  1.1 In your IDE, checkout the "cluster" branch (and create your sbatch file in the "cluster" folder in case its not already existing (you can use the existing ones as template))
  1.2 commit and push your progress
3. On the cluster, clone/update the repo and checkout the latest version of the "cluster_config" branch (it should contain your sbatch script)
4. Make adaptions to the script if needed (adapt to your venv and repo and output file location)
5. Run the sbatch script

## Analyse Groundtruth results

There should be some notebooks and scripts in the repo to do that.