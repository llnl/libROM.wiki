# Motivation

The overall ROM workflow involves several stages: offline FOM sample generation, POD/DMD training, projection-ROM operator building, and online ROM prediction. These stages in general cannot be executed automatically by one click:
- some manual pre/post-processing are required at each stage;
- even with the shell scripts that automatize such pre/post-processing, it is necessary for large-scale simulations to be submitted to a job-queueing system (such as slurm/moab) and wait for the queue and the actual job to be complete.

[merlin](https://merlin.readthedocs.io/en/latest/) makes the workflow seamless and automatic, even combined with HPC job submission system. Main advantages of using merlin are:

- Can overview/orchestrate the entire workflow with one `yaml` file
- HPC job submission can be automatic: the jobs will be submitted, queued, executed automatically as soon as the prerequisite jobs are complete.
- Each execution case is containerized: an execution of the workflow stores in a separate directory all the command scripts, the results, and the error messages. This helps debugging of the workflow. Also, it prevents unintended data corruption from the previous runs.

# Prerequisites

## Installation

The installation procedure for merlin is well documented [here](https://merlin.readthedocs.io/en/latest/tutorial/2_installation/).

## Server configuration

merlin can be used locally without any job submission, and in such case no server is required to be configured. In order to support job submission in parallel, server is required to be configured for merlin. Detailed procedures are documented in [the merlin documentation](https://merlin.readthedocs.io/en/latest/).

For LC machines, dedicated IT servers can be created and configured. For the detailed instructions, see [LLNL LC confluence page](https://lc.llnl.gov/confluence/display/MERLIN/LaunchIT+Configuration).

# Heat conduction demo

This demo executes the workflow equivalent to `examples/dmd/heat_conduction_hdf.sh`. For detail setup of the workflow, see `examples/merlin/heat_conduction_hdf.yaml`.

## Instruction

### Starting location
Assuming the libROM is built at `$LIBROM_DIR`, we move to `$LIBROM_DIR/examples/merlin`. We should see two files available,

<img width="592" alt="Screenshot 2024-05-02 at 2 16 57 PM" src="https://github.com/LLNL/libROM/assets/16692800/2194c76c-4b17-4e87-9f63-4ad80d650d92">

`heat_conduction_hdf.yaml` is the merlin config file for orchestrating the entire workflow. `heat_conduction_hdf_samples.csv` provides the sample parameter values that will be run in the workflow.

### Case 1: running locally
If not using the server, we can use merlin locally. We first set up the batch type in `heat_conduction_hdf.yaml`:
```
batch:
   type: local
```

Simply running the following command will start the workflow: 
```
merlin run --local heat_conduction_hdf.yaml
```

### Results

If the workflow is initiated, whether it is successful or not, a new directory `heat_conduction_hdf_cases` is created:

<img width="855" alt="Screenshot 2024-05-02 at 2 24 42 PM" src="https://github.com/LLNL/libROM/assets/16692800/12e834b4-73f3-47c4-ab0f-844969e3648e">

The result of the workflow we just executed is all stored in a directory tagged with a time stamp, `heat_conduction_hdf_cases/heat_conduction_hdf_20240502-142042`:

<img width="953" alt="Screenshot 2024-05-02 at 2 27 48 PM" src="https://github.com/LLNL/libROM/assets/16692800/c7fdd121-08da-4633-8168-aa1629eedfb7">

This result directory has the following structure:
```
   heat_conduction_hdf_cases
   |- heat_conduction_hdf_$(time_label)
      |- dmd_data
      |- dmd_list
      |- merlin_info
      |- prepare_dir
      |- sample_foms
      |- test_fom
```

Each directory corresponds to:
- `dmd_data`: snapshots for the training/test parameter values
- `dmd_list`: list files for parameter values
- `merlin_info`: detailed merlin info that corresponds to this run case
- `prepare_dir`: command script/output/error of the step `prepare_dir`
- `sample_foms`: command script/output/error of the step `sample_foms`
- `test_fom`: command script/output/error of the step `test_fom`

For the step `test_form`, the results are stored as follows:

<img width="1045" alt="Screenshot 2024-05-02 at 2 32 15 PM" src="https://github.com/LLNL/libROM/assets/16692800/22fc3de8-f99b-4ff6-911e-c79bc4181f10">

- `MERLIN_FINISHED` is an empty text file that indicates the successful run of the step `test_fom`.
- `test_fom.sh` is the actual command line script that was executed for the step.
- `test_fom.out` is the output result of executing `test_fom.sh`
- `test_fom.err` is the error message from executing `test_fom.sh`, if failed. If successful, this file is an empty text file.

### Case 2: running distributed
If running distributed way, the batch type in `heat_conduction_hdf.yaml` should be set to `flux`. Also the bank and resources should be specified:
```
batch:
   type: flux
   bank: asccasc
   queue: pdebug
   shell: /bin/bash
   nodes: 1
```

We first run the configuration file to initiate the workflow,
```
merlin run heat_conduction_hdf.yaml
```

<img width="1728" alt="Screenshot 2024-05-02 at 2 38 40 PM" src="https://github.com/LLNL/libROM/assets/16692800/59473a64-acd4-4815-af18-3dc887cc5c46">

Unlike running locally, this does not start the jobs immediately. Rather, this initiate the *workers* in the server (configured for merlin), staying in the server until the workflow is finished. We then let the workers start the jobs:

```
merlin run-workers heat_conduction_hdf.yaml
```
This will return a similar command-line output as in case 1. Once all the jobs are finished, we should stop the workers,

```
merlin stop-workers
```

This will create the same result directory as for the case 1.