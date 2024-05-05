# How to run cluster jobs 

Describes how to run cluster jobs (groundtruth generation or training/evaluation)

## Base Cluster Setup

Datasets and Outputs shall be stored at the team folder on the cluster:
1. **outputs**: `/cluster/courses/3dv/data/team-2/outputs` (ex. `/cluster/courses/3dv/data/team-2/outputs/results/superpoint_gt_test`)
2. **datasets**: `/cluster/courses/3dv/data/team-2` (ex. `/cluster/courses/3dv/data/team-2/minidepth`)

To run jobs on the cluster we setup our own repository in our home folder:

1. clone this repo to your home folder
2. create a venv for the repo
3. activate the venv and install the packages as described in the README

## General Steps to run a job

_INFO: if you want to do it the dirty way you can also copy the settings.py from the "cluster_config" branch to your own branch_

To run a job we use the branch **cluster_setup** where the settings.py file is set to work with the cluster (adapted DATA_PATH, TRAINING_PATH etc). It also contains a folder "cluster" where the sbatch scripts are and shall be stored.

0. Make sure the "cluster_config" branch contains the latest changes you need for the job by REBASING it on main branch!
1. In case the sbatch script is not already existing
  1.1 In your IDE, checkout the "cluster_config" branch (and create your sbatch file in the "cluster" folder in case its not already existing (you can use the existing ones as template))
  1.2 commit and push your progress
3. On the cluster, clone/update the repo and checkout the latest version of the "cluster_config" branch (it should contain your sbatch script)
4. Make adaptions to the script if needed (adapt to your venv and repo and output file location)
5. Run the sbatch script

## Analyse Groundtruth results

There should be some notebooks and scripts in the repo to do that.

## Run training

To run a training job, the respective cluster config must run one of the following commands:
(We assume working directory to be the root directory of the repository "glue-factory")

### Fresh Training

`python -m gluefactory.trasin [EXPERIMENT_NAME] --conf gluefactory/configs/jpldd.yaml`

The `[EXPERIMENT_NAME]` defines the name of the experiment and therefor the folder name where its stored under TRAINING_PATH/[EXPERIMENT_NAME].
An experiment stores the used configuration, the tensorboard logs as well as a copy of the codebase it was run on and checkpoints (as .tar files).
A checkpoint stores the state dictionary of a model as well as its evaluation results for this state.

_I recommend to create and commit a new config file (the one used as --conf) for each new training run so that we keep an overview_

### Restore/continue an experiment

Instead of a new training we can continue an experiment by simply adding `--restore` to the command and use the experiment name of the experiment we want to continue. A config must not be specified in this case.

`python -m gluefactory.trasin [EXPERIMENT_NAME_TO_CONTINUE] --restore`

### Start new experiment but start on state of an other experiment

In this case we start a new experiment(start from 1st epoch, own config, new experiment folder). But we load the weights from the bets chekpoint from an existing experiment. Loading of the state dictionary is done with _strict=False_ so that another architecture is possible.

To do it, list the name of the experiment in the config yaml file at the point "load_experiment".

## See training progress with tensorboard

The training creates logs for tensorboard. To view them, you can donwload the experiment folder to your own machine and start tensorboard with
`tensorboard --logdir path/to/experiment_folder` (venv with installed tensorboard required)

_INFO: I have not tested whether tensorboard is accessible on the cluster!_