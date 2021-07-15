# Overview
There are two locations where important directories/files are located: 
1. /data/RBL_NCI/Pipelines/Talon_Flair/
   - Includes the directory for current pipeline versions
     > v0.1

     > v1.0
2. /data/CCBR_Pipeliner/Talon_Flair/testing
   - Includes the following files: 
     > ├── fastq_files
     > │   ├── barcode01.fastq
     > │   ├── barcode02.fastq
     > │   └── barcode03.fastq

     > ├── manifests
     > │   ├── deg_example.tsv
     > │   └── sample_example.tsv

     > └── snakemake_configs
     > │   ├── snakemake_config_1.yaml
     > │   ├── snakemake_config_2.yaml
     > │   └── snakemake_config_3.yaml

## Preparation
You'll need to either pull the Git version from GitHub (1A) or copy a tagged version to your local directory (1B). Then you'll need to load snakemake to run the pipeline.

### Get the pipeline
1A. Clone the github repository to your local filesystem.
```
# Clone Repository from Github
cd /path/to/store/pipeline
git clone https://github.com/RBL-NCI/RBL_RBL3.git
```
1B. Copy tagged version to your local directory
```
# Copy to your local dir
cp -r /data/RBL_NCI/Pipelines/Talon_Flair/v1.0 /path/to/store/pipeline
```
### Load Snakemake
Load Snakemake to your environment.
```bash
# Recommend running snakemake>=5.19
module load snakemake
```

## Prepare the required inputs
There are three required inputs for each run: 1) snakemake_config.yaml 2) samples.tsv manifest 2) deg_manifest.tsv. Files are already configured for testing as follows:
- Test1 - Three samples, no cleanup, no masking
   - This dataset will run three samples without cleaning up the sample (clean_transcripts="N") or masking the reference (masked_reference="N").
- Test2 - Small dataset, no cleanup, masking
   - This dataset will run three samples with cleaning up the sample (clean_transcripts="N") but does not mask the reference (masked_reference="Y").
- Test3 - Small dataset, cleanup, masking
   - This dataset will run three samples with cleaning up the sample (clean_transcripts="Y") and masking the reference (masked_reference="Y").

### Copy the snakemake config
Determine which test you are to run, and execute the appropriate command. Note that the only file that must be copied is the snakemake_config file. The sample manifest and deg manifest will be automatically added to your workflow.
```
# Change your working directory to the RBL3 repo downloaded or copied in step1A/B
cd /path/to/store/pipeline/v1.0/RBL_RBL3/

#if running Test1
cp /data/RBL_NCI/Pipelines/Talon_Flair/testing/snakemake_configs/snakemake_config_1.yaml config/snakemake_config.yaml

#if running Test2
cp /data/RBL_NCI/Pipelines/Talon_Flair/testing/snakemake_configs/snakemake_config_2.yaml config/snakemake_config.yaml

#if running Test3
cp /data/RBL_NCI/Pipelines/Talon_Flair/testing/snakemake_configs/snakemake_config_3.yaml config/snakemake_config.yaml
```

### Edit the snakemake config
Open and edit the cd /path/to/store/pipeline/RBL_RBL3/config/snakemake_config.yaml file and edit the following parameters:
- #path to rbl3 directory
  - source_dir: "/path/to/RBL_RBL3/"

- #path to output directory
  - output_dir: "/path/to/output/dir/"

## Run the Pipeline
1. Dry-Run
```
sh run_snakemake.sh dry-run
```

2. Execute pipeline on the cluster
```
sh run_snakemake.sh cluster
```

3. Execute pipeline locally
```
sh run_snakemake.sh local
```

4. Unlock directory (after failed partial run)
```
sh run_snakemake.sh unlock
```