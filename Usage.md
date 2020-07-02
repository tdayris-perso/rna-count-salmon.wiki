# Usage

## Local usage

Here is your command line:

```{sh}
snakemake
```

Yes. Nothing more as long as you have [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/), [MultiQC](https://multiqc.info/), and [Salmon](https://salmon.readthedocs.io/en/latest/) in you `PATH`.

However, conda provides an efficient way to dynamically build virtual environments and to double check your tool versions, that's why we recommend:

```{sh}
snakemake --use-conda
```

And if you want to be sure that your OS is not interfering with your run, then use:

```{sh}
snakemake --use-conda --use-singularity
```

I won't detail more of the Snakemake possibilities, please see [their documentation](https://snakemake.readthedocs.io/en/stable/executable.html). However, many users like the following:

```{sh}
snakemake --use-conda --use-singularity --reason --printshellcmds
```

With these supplementary arguments, you will have the executed command lines printed to your STDOUT, and each rule will give you the reason why it is being executed. Nice, isn't it ?

## PBS Torque

In addition to the previous arguments, one might want to use this pipeline on a PBS Torque cluster.

```{sh}
snakemake --cluster " qsub -l walltime=00:{resources.time_min}:00,nodes=1:ppn={threads},mem={resources.mem_mb}mb -V " --use-conda --use-singularity --reason --printshellcmds --jobs 20  --restart-times 3
```

## Slurm

In addition to the previous arguments, one might want to use this pipeline on a Slurm cluster.

```{sh}
snakemake --cluster " sbatch --mem={resources.mem_mb}M --cpus-per-task={threads} --time={resources.time_min} " --use-conda --use-singularity --reason --printshellcmds --jobs 20  --restart-times 3
```

## Profiles

Use the Snakemake profiles if you have one that suits you:

```{sh}
snakemake --profile <your_profile>
```


## Report

This pipeline provides detailed report through the [snakemake reporting](https://snakemake.readthedocs.io/en/stable/snakefiles/reporting.html#reports) argument:


```{sh}
snakemake <previous arguments> --report <your_profile>.html
```
