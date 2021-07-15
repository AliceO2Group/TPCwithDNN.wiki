### Obtaining the package, virtual environment

**NOTE:** The instructions here refer to the ALICE ML server only. You can find the instructions for the Google Cloud machines [here](https://github.com/AliceO2Group/TPCwithDNN/wiki/Installation-on-Google-Cloud).<br>
The software might run in other environments but the setup does only explain how to use it on this particular machine.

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

From inside the virtual environment, change to `TPCwithDNN` where you can find `setup.py`. To install the package with all its dependencies, run

```bash
pip install -e .
```