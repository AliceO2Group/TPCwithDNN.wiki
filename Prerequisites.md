## How to install the software on aliceml:

Download the TPCwithDNN repository:

```
git clone https://github.com/ginnocen/TPCwithDNN.git
```

Move inside the package to get to the executable script:
```
cd TPCwithDNN/tpcwithdnn
```
Load a ready-to-go virtual environment:
```
source load.sh
```
Now you are ready to run the steering script:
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
