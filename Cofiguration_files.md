# Configuration

Two configuration files are required for this pipeline:

    - `config.yaml` contains command line arguments, reference paths, and system options. This is a [yaml](https://en.wikipedia.org/wiki/YAML) file.
    - `design.tsv` contains sample's identifiers and paths. This is a [TSV](https://en.wikipedia.org/wiki/Tab-separated_values) file

We suggest that you use provided scripts to build configuration files, and then modify them if needed. Most of the time, these scripts will be enough for you.
Just look at:

    - `prepare_config.py`
    - `prepare_design.py`

However, if you want to, you can build them manually: every single part of these files are described below.

## Automatic configuration building

### `config.yaml`

Use `prepare_config.py` located in the folder `scripts` to automatically build the `config.yaml` file. It is a command line interfaced python 3 script, which you'll be able to run as soon as you activated the provided conda environment.


    # Activate conda environment
    conda activate ngs-cleaning

    # Get help about command line arguments
    python3 /path/to/ngs-cleaning/scripts/prepare_config.py -h

Please find below a usage examples:


    # Whole pipeline
    python3.8 /path/to/ngs-cleaning/scripts/prepare_config.py --run-fqscreen


### `design.tsv`

Use `prepare_design.py` located in the folder `scripts` to automatically build the `design.tsv` file. It is a command line interfaced python 3 script, which you'll be able to run as soon as you activated the provided conda environment.


    # Activate conda environment
    conda activate ngs-cleaning

    # Get help about command line arguments
    python3 /path/to/ngs-cleaning/scripts/prepare_design.py -h


Please find below some usage examples:


    # Single ended reads example:
    python3.7 /path/to/ngs-cleaning/scripts/prepare_design.py tests/reads --single

    # Paired-end libary example:
    python3.7 /path/to/ngs-cleaning/scripts/prepare_design.py tests/reads

    # Search in fastq files sub-directories:
    python3.7 /path/to/ngs-cleaning/scripts/prepare_design.py tests --recursive


## Detailed content of the `config.yaml`

This is a [yaml](https://en.wikipedia.org/wiki/YAML) file. The following keys are required (in any order):


    # As simple key: value
    design: /path/to/design_file.tsv (string)
    workdir: /path/to/workdir (string)
    threads: maximum number of threads (integer)
    singularity_docker_image: name of a docker/singularity image (string)
    run_fqscreen: whether to run FastQ Screen or not (boolean)
    # As key: list of values
    cold_storage:
      - /path/to/cold_storage1 (string)
      - /path/to/cold_storage2 (string)
      ...
    # As key: key: value
    params:
      copy_extra: extra parameters for bash `cp` (string)
      fastp_extra: extra parameters for FastP (string)
      fastq_screen_aligner: Aligner name for FastQ Screen (bowtie or bowtie2)
      fastq_screen_config: Path to FastQ Screen configuration file (string)
      fastq_screen_subset: Size of the subset of reads used by FastQ Screen (integer)


A complete config.yaml file would look like this:


      cold_storage:
      - ' '
      config: config.yaml
      design: design.tsv
      params:
      fastp_extra: --overrepresentation_analysis
      fastq_screen_aligner: bowtie2
      fastq_screen_config: fastq_screen_config.tsv
      fastq_screen_subset: 100000
      singularity_docker_image: docker://continuumio/miniconda3:4.4.10
      threads: 1
      workdir: /home/tdayris/Documents/Developments/ngs-cleaning
      run_fqscreen: false


## Detailed content of the `design.tsv`


This is a [TSV](https://en.wikipedia.org/wiki/Tab-separated_values) file describing our analysis. The column order is not relevant. If you want to build it manually, use your favorite tabular-file editor.

It must contain the following columns:

    * Sample_id: the name of each samples
    * Upstream_file: path to the upstream fastq file

The optional columns are:

    * Downstream_file: path to downstream fastq files (usually your R2 in paired-end libraries)
    * Any other information


An paired-end miniamal-example would be:

| Sample_id | Upstream_file    | Downstream_file  |
|:----------|:-----------------|:-----------------|
| Sample 1  | /path/to/1.R1.fq | /path/to/1.R2.fq |
| Sample 2  | /path/to/2.R1.fq | /path/to/2.R2.fq |
