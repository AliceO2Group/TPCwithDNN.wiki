### Obtaining the package, virtual environment

**NOTE:** The instructions here refer to the ALICE ML server only. You can find the instructions for the Google Cloud machines [here](https://github.com/AliceO2Group/TPCwithDNN/wiki/Installation-on-Google-Cloud) The software might run in other environments but the setup does only explain how to use it on this particular machine.

Change to a directory where you want to place the `TPCwithDNN` package. In there, type

```bash
git clone https://github.com/AliceO2Group/TPCwithDNN.git
```

and you will find a new directory `TPCwithDNN`.

As we use RootInteractive that depends on AliRoot, you need to build AliRoot and enter its environment:
```bash
alienv enter AliRoot/latest
```

To keep the `python` environment clean, we will use a virtual environment for the software setup. Dealing with that is handled by `TPCwithDNN/load.sh` and there are 3 scenarios when you type

```bash
source load.sh # This you can actually source from anywhere
```

1. If the environment has not been created yet, sourcing will create and enter it.
2. Being inside the environment, sourcing it again will leave the environment.
3. Outside of the environment, `source load.sh --recreate` will delete and re-install it.

### Installation

From inside the virtual environment, change to `$CLONE_TOP_DIR/TPCwithDNN` where you can find `setup.py`. To install the package with all its dependencies, run

```bash
pip install -e .
pip install root_pandas # Installed separately as it depends on machine-specific ROOT
```

Now, you are good to go and you can run the code! Type:

```bash
cd tpcwithdnn/
python steer_analysis.py
```

You can define which step of the analysis you want to run by configuring the database:
```bash
vim default.yaml
```
The parameters of the ML analysis can be configured here:
```bash
vim database_parameters_DNN_fluctuations.yml
```

<!---
## How to install the software on aliceml:

Download the TPCwithDNN repository:
```
git clone https://github.com/AliceO2Group/TPCwithDNN.git
```
Move to the package:
```
cd TPCwithDNN
```
Load a new virtual environment and install required packages:
```
source load.sh
pip install -e .
```
Now you are ready to run the steering script:
```
cd tpcwithdnn
python steer_analysis.py
```
You can define which step of the analysis you want to run by configuring the database:
```
vim default.yaml
```
The parameters of the ML analysis can be configured here:
```
vim database_parameters_DNN_fluctuations.yml
```
-->

<!---
Create your own virtual environment and load it: 

```bash
ml-create-virtualenv
ml-activate-virtualenv

```

Activate ROOT taken from the machine installation:
```
ml-activate-root
```

Clone the following package where you can find a set of existing tools useful for this analysis and a setup configuration for downloading all the needed packages:

```bash
git clone https://github.com/ginnocen/MachineLearningHEP.git
```

```bash
cd MachineLearningHEP
pip3 install -e .
```
Now also install root_numpy

```
pip3 install root_numpy
```

Now download the TPCwithDNN repository:

```
git clone https://github.com/ginnocen/TPCwithDNN.git
```

Move inside the package to get to the executable script:
```
cd TPCwithDNN/tpcwithdnn
```
To run the exercise you can do:
```
python steer_analysis.py
```
You can define which step of the analysis you want to run by configuring the database:
```
vim default.yaml
```
The parameters of the ML analysis can be configured here:

```
vim database_parameters_DNN_fluctuations.yml
```
-->
