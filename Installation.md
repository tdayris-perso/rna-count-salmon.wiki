# Automated Installation

## Pypi

You can simply install rna-count-salmon pipeline with the following command line:

```{sh}
python3 -m pip install rna-count-salmon
```
If you use this installation method, the `rna-count-salmon.py` script will be callable from anywhere on your system.

# Manual installation

If you use this installation method, the `rna-count-salmon.py` script will require an absolute path to source to work.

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
```

You can alternatively try the script: `setup.sh` within the `.circleci ` directory, by typing `bash .circleci/setup.sh`. But remember, this is provided for machine without either conda, nor miniconda installed.


## Clone this workflow

The next step to use this workflow is to clone it to your computer. This can be easily done with git (which you have installed in your virtual environment few seconds ago!

Here we go:

```{sh}
git clone https://github.com/tdayris-perso/rna-count-salmon.git
```


## Install Snakemake pre-requisites within Conda

We are going to use Python 3.7. No other options. Forget about python 2.7, it will be dropped out of support before 2020'. In [rna-count-salmon](https://github.com/gustaveroussy/rna-count-salmon), we use [formatted strings](https://docs.python.org/3/library/stdtypes.html#printf-style-string-formatting) available at python 3.6. It is not excluded that further development will include python 3.7 exclusive behaviors. Go for latest python !

A [yaml]() description of all dependencies is embedded with this work flow under `envs/workflow.yaml`. Install all dependencies with:

```{sh}
conda env create --file envs/workflow.yaml
```

In which `python`, `datrie`, `snakemake`, `pandas` and `git` are non-optional and essential. `Pytest`, is used to perform unit-testing. Finally, `jinja2`, `pygraphviz`, `flask`, `openssl`, `zlib`, and `networkx` are here to handle dynamic snakemake's reporting.

Every single time you will use this pipeline, you have to activate that conda environment. The activation command will not be repeated everywhere in this wiki, so please, don't forget it!
