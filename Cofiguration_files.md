# Configuration

Two configuration files are required for this pipeline:

    - `config.yaml` contains command line arguments, reference paths, and system options. This is a [yaml](https://en.wikipedia.org/wiki/YAML) file.
    - `design.tsv` contains sample's identifiers and paths.

We suggest that you use provided scripts to build configuration files, and then modify them if needed. Most of the time, these scripts will be enough for you.
Just look at:

    - `rna-count-salmon.py config`
    - `rna-count-salmon.py design`

However, if you want to, you can build them manually: every single part of these files are described below.

## Automatic configuration building

### `config.yaml`

Use `rna-count-salmon.py config` located in the root folder to automatically build the `config.yaml` file. It is a command line interfaced python 3 script, which you'll be able to run as soon as you activated the provided conda environment.


    # Activate conda environment
    conda activate rna-count-salmon

    # Get help about command line arguments
    python3 /path/to/rna-count-salmon/rna-count-salmon.py config -h

Please find below some usage examples:


    # Whole pipeline
    python3.7 /path/to/rna-count-salmon/scripts/rna-count-salmon.py config /path/to/fasta_file.fa /path/to/file.gtf

    # No quality controls, only quantification
    python3.7 /path/to/rna-count-salmon/scripts/rna-count-salmon.py config /path/to/fasta_file.fa /path/to/file.gtf --no-fastqc --no-multiqc

    # Whole pipeline, verbose mode activated
    python3.7 /path/to/rna-count-salmon/scripts/rna-count-salmon.py config /path/to/fasta_file.fa /path/to/file.gtf -v


### `design.tsv`

Use `rna-count-salmon.py design` located in the root folder to automatically build the `design.tsv` file. It is a command line interfaced python 3 script, which you'll be able to run as soon as you activated the provided conda environment.


    # Activate conda environment
    conda activate rna-count-salmon

    # Get help about command line arguments
    python3 /path/to/rna-count-salmon/rna-count-salmon.py design -h


Please find below some usage examples:


    # Single ended reads example:
    python3.7 /path/to/rna-count-salmon/rna-count-salmon.py design tests/reads --single

    # Paired-end libary example:
    python3.7 /path/to/rna-count-salmon/rna-count-salmon.py design tests/reads

    # Search in fastq files sub-directories:
    python3.7 /path/to/rna-count-salmon/rna-count-salmon.py design tests --recursive


## Detailed content of the `config.yaml`

Note: Since version 1.7, GTF is required.

This is a [yaml](https://en.wikipedia.org/wiki/YAML) file. The following keys are required (in any order):


    # As simple key: value
    design: /path/to/design_file.tsv (string)
    workdir: /path/to/workdir (string)
    threads: maximum number of threads (integer)
    singularity_docker_image: name of a docker/singularity image (string)
    # As key: list of values
    cold_storage:
      - /path/to/cold_storage1 (string)
      - /path/to/cold_storage2 (string)
      ...
    # As key: key: value
    ref
      fasta: /path/to/fasta_file.fa (string)
      gtf: /path/to/gtf_file.gtf (string)
    params:
      copy_extra:extra parameters for bash `cp` (string)
      libType: Salmon's library type
      salmon_index_extra: salmon index optional parameters (string)
      salmon_quant_extra: salmon quant optional parameters (string)
    workflow
      fastqc: weather to run fastqc or not (boolean)
      multiqc: weather to run multiqc or not (boolean)
      aggregate: weather to aggregate counts of all samples into a single table (boolean)


A complete config.yaml file would look like this:


    design: design.tsv
    workdir: .
    threads: 1
    singularity_docker_image: docker://continuumio/miniconda3:4.4.10
    cold_storage:
      - /media
    ref:
      fasta: /path/to/genome/sequence.fa
      gtf: /path/to/genome/annotaton.gtf
    workflow:
      fastqc: true
      multiqc: true
      aggregate: true
    params:
      copy_extra: --parents --verbose
      libType: ISF
      salmon_index_extra: \-\-kmerLen 5
      salmon_quant_extra: \-\-noBiasLengthThreshold \-\-minAssignedFrags 1 \-\-noEffectiveLengthCorrection
        \-\-noLengthCorrection \-\-fasterMapping \-\-noFragLengthDist \-\-allowDovetail
        \-\-numPreAuxModelSamples 0 \-\-numAuxModelSamples 0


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
