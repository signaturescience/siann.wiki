# Install

## Overview
It is suggested to install SIANN through conda to be sure all package requirements and dependencies are ready-to-go! Since SIANN requires python version 2.0., it is recommended to first create a conda environment with this required version of python. Once your conda environment is set up and activated it installing SIANN is quick and simple. First, lets make sure you have conda set up and ready for installation.  

### Conda Install

You can install the latest version of Miniconda using the following commands: 

```sh
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh 
```

We recommend accepting the defaults and typing "yes" when prompted to add the Miniconda installation location to your path. This makes entering the virtual environment easier in the future.

Restart the terminal, then see if and where conda is installed:

```sh
which conda  
```

Verify that conda 4.6.14 or later is installed:

```sh
conda --version 
``` 

To update conda:

```sh
conda update -n base conda
```  

**Removal:**
To remove your old version of conda before installation, there are instructions here:
[conda instructions](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html). 

## Create Conda Environment for SIANN
The 'siann' environment and python dependency can be installed with the following command: 
```sh
conda create -n siann -c bioconda python=2 siann
``` 

You can activate and deactivate this environment by following the commands below. This can be executed from any directory. It is important to make sure you have activated the _siann_ environment every time you start a new session for running SIANN. For now, practice turning it on and off.

Activate the SIANN virtual environment: 

```sh
conda activate siann
```

If you are inside the SIANN virtual environment, it will show:

```sh
(siann)[user@localhost ~]$
```

To de-activate:  

```sh
(siann)[user@localhost ~]$ conda deactivate
```

If you are outside the virtual environment, it will show:

```sh
[user@localhost ~]$
```

Re-activate the SIANN environment before you proceed with this documentation.


## Install SIANN via Conda

with your SIANN environment activated, you can install SIANN through conda: 
```sh
conda install -c bioconda siann
```

With SIANN now installed, you can execute SIANN and view all the available options with the following command:
```sh
siann.py --help
```
```
usage: siann.py [-h] [-d DB] [-t THREADS] [-p PAIRED] [--report] [--reads_out]
                [--keep_sam] -r READS --out OUT [-v]

usage: %prog [options] input output

optional arguments:
  -h, --help            show this help message and exit
  -d DB, --db DB        database of reference genomes to use
  -t THREADS, --threads THREADS
                        number of threads to use for alignment (all by
                        default)
  -p PAIRED, --paired PAIRED
                        second set of reads in pair (if any)
  --report              turn off the generation of a report
  --reads_out           turn on the output of species- and strain-specific
                        reads
  --keep_sam            retain the aligned reads in SAM format
  -r READS, --reads READS
                        Set of reads (FASTQ/FASTA) to be processed
  --out OUT             Prefix for output files
  -v, --version         print version

Please contact git@signaturescience.com with questions about this tool (C)
2020, Signature Science, LLC
```

You are now ready to setup your database to analyze your data through SIANN [Database Construction](https://github.com/signaturescience/siann/wiki/Getting-Started) in the Getting Started Page
