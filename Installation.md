# Complete black-box

If you feel like installing this pipeline is too long, and you're on GR's Flamingo, then you can feel lucky. Because there is a full magic method to run this pipeline! This is called "Complete black-box".

Just skip installation process. Copy/pasting one single command line can be hard. Jump on the [Complete black-box](https://github.com/tdayris-perso/rna-count-salmon/wiki/Usage#complete-black-box) usage section.

# Installation on Flamingo, the GR's computing cluster

No installation is required. Everything is shipped, cloned, downloaded and pre-indexed for you.

However, you might have noticed that we do not have any common conda repository that is both shareable and up-to-date. Do not worry, the following command line is THE ONLY ONE you will have to do to make this pipeline ready on Flamingo:

```{sh}
conda env create -f /mnt/beegfs/pipelines/rna-count-salmon/pipeline/rna-count-salmon/envs/workflow_flamingo.yaml
```

Yep, that's it! You're done with all installation and setup! Go directly to the page explaining how to use the rna-count-salmon pipeline!

You won't have to run this line anymore.

# Manual installation on your local machine

## Install conda

In order to install conda, please follow the guide lines described on the official [Conda web-page](https://docs.continuum.io/anaconda/install/).

This will likely be:

```{sh}
# Conda pre-requisites
apt-get install libgl1-mesa-glx libegl1-mesa libxrandr2 libxrandr2 libxss1 libxcursor1 libxcomposite1 libasound2 libxi6 libxtst6

# Download latest conda installer
wget https://repo.anaconda.com/archive/Anaconda3-2019.03-Linux-x86_64.sh

# Run the installer
bash ~/Downloads/Anaconda3-2019.03-Linux-x86_64.sh
conda update conda
```

You can alternatively try the script: `setup.sh` within the `.git ` directory, by typing `bash .github/workflow/setup.sh`. But remember, this is provided for machine without neither conda, nor miniconda installed.


## Clone this workflow

The next step to use this workflow is to clone it to your computer. This can be easily done with git (which you have installed in your virtual environment few seconds ago!

Here we go:

```{sh}
git clone https://github.com/tdayris-perso/rna-count-salmon.git
```

## Edit environment variables in the workflow_local.yaml

Have a look at the `envs/workflow_local.yaml` file and edit the section: `variables` at your convenience. These variable must point to absolute paths, without any bashism nor variable reference.


## Install Snakemake pre-requisites within Conda

We are going to use Python 3.8. No other options. Forget about python 2.7, it will be dropped out of support before 2020'. In [rna-count-salmon](https://github.com/gustaveroussy/rna-count-salmon), we use [formatted strings](https://docs.python.org/3/library/stdtypes.html#printf-style-string-formatting) available at python 3.6. It is not excluded that further development will include python 3.9 exclusive behaviors. Go for latest python !

A [yaml](https://en.wikipedia.org/wiki/YAML) description of all dependencies is embedded with this work flow under `envs/workflow_local.yaml`. **Edit this file with expected paths.**

Install all dependencies with:

```{sh}
conda env create --file envs/workflow_local.yaml
```

In which `python`, `datrie`, `snakemake`, `pandas`, `singularity` and `git` are non-optional and essential. `Pytest`, is used to perform unit-testing. Then, `jinja2`, `pygraphviz`, `flask`, `openssl`, `zlib`, and `networkx` are here to handle dynamic snakemake's reporting. `ipython`, `bashlex`, `black` are here for development purpose and file edition.

Every single time you will use this pipeline, you have to activate that conda environment. The activation command will not be repeated everywhere in this wiki, so please, don't forget it!
