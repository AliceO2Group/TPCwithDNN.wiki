# Using virtualenv

## Pre-requisities

- Python >= 3.9
- NVIDIA GPU with CUDA installed
- `dist-utils`: `sudo apt install python3-distutils`
- `virtualenv`: `pip install virtualenv`

## Obtaining the package

Change to a directory where you want to place the `TPCwithDNN` package. In there, type

```bash
git clone https://github.com/AliceO2Group/TPCwithDNN.git
```
and you will find a new directory `TPCwithDNN`.

## RootInteractive
Note: Parts of RootInteractive depend on AliRoot, so you need to build and source AliRoot to use some of the features. These features are used in the processing of the validation data to create nd histograms and pdf maps.
<!--
If you don't use the RootInteractive parts (notebooks with validation plots), you can process without AliRoot. You might see some warnings after launching the software but this doesn't affect the program logic.
-->
```
python3 -m pip install git+https://github.com/miranov25/RootInteractive
```

## Prepare the virtual environment

To keep the `python` environment clean, we will use a virtual environment for the software setup. Dealing with that is handled by `TPCwithDNN/load.sh` and there are 3 scenarios when you type:

```bash
source load.sh # This you can actually source from anywhere
```

1. If the environment has not been created yet, sourcing will create and enter it.
2. Being inside the environment, sourcing it again will leave the environment.
3. Outside of the environment, `source load.sh --recreate` will delete and re-install it.

At the beginning of `load.sh` you should check and adjust the paths to your CUDA and AliRoot installations.

From inside the virtual environment, change to `TPCwithDNN/` where you can find `setup.py`. To install the package with all its dependencies, run

```bash
pip install -e .
```

# Using singularity containers

Instructions on how to build the singularity container and the required software are collected in the alice-tpc-offline code repository in the directory JIRA/ATO-500/machineLearning. The following readme gives a compact summary: https://gitlab.cern.ch/alice-tpc-offline/alice-tpc-notes/-/blob/master/JIRA/ATO-500/machineLearning/READMECompact.md.

# Google Cloud
You can find the instructions for the Google Cloud machines [here](https://github.com/AliceO2Group/TPCwithDNN/wiki/Installation-on-Google-Cloud).