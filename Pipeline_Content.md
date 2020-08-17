# Pipeline content

## Global workflow

This workflows takes fastq files and cleans them according to the parameters provided by FastP. The trimmed reads are sent to FastQ Screen for contamination research, and MultiQC for quality reporting.

If you use this pipeline, cite them all, please!

### FastP

[FastP](https://github.com/OpenGene/fastp) is a tool designed to perform trimming alongside with two quality controls (pre/post cleaning) in order to have a better view of the cleaning results without multiplying the number of commands and tools. I has been cited more than 600 time sint its publication.

Citation:

*   Chen, Shifu, et al. "fastp: an ultra-fast all-in-one FASTQ preprocessor." Bioinformatics 34.17 (2018): i884-i890.

### MultiQC

[MultiQC](https://multiqc.info/), just like FastQC, do not have any other purpose than quality metrics. It gathers all Flagstat and all FastQC individual metrics into one single report. I has been cited more than 800 times since its publication.

Citation:

*   Ewels, Philip, et al. "MultiQC: summarize analysis results for multiple tools and samples in a single report." Bioinformatics 32.19 (2016): 3047-3048.


### Salmon

[FastQ Screen](https://www.bioinformatics.babraham.ac.uk/projects/fastq_screen/) is a program that screens a library of sequences against several pre-processed databases. It aims to identify contaminations. It has been cited more than 800 times since its publication.

Citation:

*   Wingett, Steven W., and Simon Andrews. "FastQ Screen: A tool for multi-genome mapping and quality control." F1000Research 7 (2018).

### Snakemake

[Snakemake](https://snakemake.readthedocs.io) is a pipeline/workflow manager written in python. It is used to handle the tools interaction, dependencies, command lines and cluster reservation. It is the skeleton of this pipeline. This pipeline is powered by the [Snakemake-Wrappers](https://snakemake-wrappers.readthedocs.io), the [Snakemake Workflows](https://github.com/snakemake-workflows), and the [conda](https://anaconda.org) project.

Citation:

* Köster, Johannes, and Sven Rahmann. "Snakemake—a scalable bioinformatics workflow engine." Bioinformatics 28.19 (2012): 2520-2522.
