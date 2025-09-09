[_improv_](https://github.com/project-improv/improv) is a streaming software platform that is designed to enable adaptive experiments. By analyzing data as they are acquired, we can gain insights into the current brain state in real-time and use this information to dynamically adjust an experiment's while data collection is ongoing. This page will help through the installation process and run through demos to ensure successful installation. (Note: there is a [TLDR](#tldr) section for those who just need a quick reminder of commands).

# Download and Installation
## Clone repositories
### For Draelos Lab's improv SSH: 
```
git clone git@github.com:draeloslab/improv.git
```
### For CaImAn SSH:
```
git clone git@github.com:project-improv/CaImAn.git
```
### For pandastim SSH:
```
git clone git@github.com:draeloslab/pandastim.git
```

### For BayesOpt SSH:
```
git clone git@github.com:draeloslab/BayesOpt.git
```
You'll need to be in the _improv_ branch for the BayesOpt repo. 

## Install Miniforge

First, we need to install [`Miniforge`](https://github.com/conda-forge/miniforge) to have access to conda and mamba. Download the right Miniforge file for your OS, and then install using the terminal:
```
bash Miniforge3-$(uname)-$(uname -m).sh -u
```
Once, the installation process is complete, double check installation by checking the versions of conda and mamba
```
mamba --version # this will return both mamba and conda versions
conda --version
```
If you run into the error that conda or mamba is not a found command, make sure that the path recognizes `Miniforge`
```
export PATH='/path/to/miniforge/bin:$PATH"
```
and replace '/path/to/miniforge/bin' with the correct path.

## Set up environment
Create and activate an environment, called _improv_ using either conda or mamba and specifiy a Python version of 3.10.
```
conda create -n improv python=3.10
conda activate improv
```
Once created, double check creation by checking Python version
```
python --version
```
and check the environment's module list
```
conda list
```
If you do not see Python or pip in the module list, you may need to manually install those. 

## Install _improv_ modules into the environment
Make sure that you are in your `improv` environment before installing.
```
pip install build
python -m build
pip install -e .  # pip install --editable . 
```

You'll probably need to pip install some extra modules as well: 
```
pip install opencv-python-headless ipywidgets ipython scikit-image scikit-learn tqdm pynwb ipyparallel holoviews tensorflow peakutils pims pyqtgraph zarr numba
```

Also, make sure that the `numpy` version is <2 (`numpy==1.26.4` is fine)

If you are planning on using _plasma_ instead of _redis_, you will need to `pip install pyarrow==9.0.0`

Once you've done that, you'll need to install `CaImAn` into your conda environment:

```
cd /path/to/caiman/
pip install -e .
```
If you're running on Linux, you'll need to set up environment variables:
```
export MKL_NUM_THREADS=1
export OPENBLAS_NUM_THREADS=1
export VECLIB_MAXIMUM_THREADS=1
```
If you're running on Windows, run the same commands but replace `export` with `set`

# Redis Data Store
Currently, _improv_ is using the [Redis](https://redis.io) data store. To install redis, do the following steps:

To install on Ubuntu:
```
sudo apt-get update
sudo apt-get install redis
```
To test if it's been installed correctly, run the `redis-cli`:
```
redis-cli
```
And test with the `ping` command
```
127.0.0.1:6379> ping
PONG
```

You'll also need to `pip install redis` in your _improv_ environment


# Running _improv_ Demos
## Minimal Demo
To check that _improv_ has been installed correctly, you should test using the minimal demo. The YAML file that we are using to define our experimental pipeline is organized:
```
actors:
  Generator:
    package: actors.sample_generator
    class: Generator

  Processor:
    package: actors.sample_processor
    class: Processor

connections:
  Generator.q_out: [Processor.q_in]
```
Here, this outlines which actors are needed and which respective class is called upon.
To run this demo:
```
(improv) improv run demos/minimal/minimal.yaml
```
You should see the improv GUI pop up, where you can use the commands `setup`, `run`, `stop`, and `quit`.

# Setting up pandastim
[`pandastim`](https://github.com/Naumann-Lab/pandastim) is a package that generates visual stimuli using the Panda3d library. 

## Creating `pstim` environment (OPTIONAL)
```
conda create -n pstim python=3.10
conda activate pstim
```
```
conda install numpy scipy matplotlib zeromq
pip install panda3d zmq pandas qdarkstyle
```
Once you've activated your `pstim` environment and have installed the minimum required modules, try running one of the examples in your terminal. __NOTE: You can also just install these modules into you `improv` environment, as there are currently no conflicts with any of these modules.__ 
```
python pandastim/examples/open_loop.py
```
If you run into an issue where `pandastim` is an unknown module, you'll need to specify your `PYTHONPATH`:
```
export PYTHONPATH=$PYTHONPATH:/path/to/pandastim   # for Ubuntu
export PYTHONPATH="/path/to/pandastim:$PYTHONPATH" # for Mac
```
Running this example script, will generate a visual stimulus video.

# Running an _improv_ experiment
For a in-depth tutorial on running _improv_, check out this [how-to guide](https://github.com/draeloslab/wiki/wiki/improv:-A-How%E2%80%90to-Guide).

<a id="tldr"></a>
# TLDR
If you're simply a pro at installing improv now but need a short little tutorial for a fresh improv tutorial, look no further. Here's the TLDR version.

## Clone Repos (if you've already done this, you can skip to "[Creating improv env](#creating-env)")
```
git clone git@github.com:draeloslab/improv.git
git clone git@github.com:project-improv/CaImAn.git
git clone git@github.com:draeloslab/pandastim.git
git clone git@github.com:draeloslab/BayesOpt.git
```

For the BayesOpt repo, make sure that you are in the _improv_ branch.
```
git checkout improv
```

<a id="creating-env"></a>
## Creating improv env 
```
conda create -n improv python=3.10
conda activate improv

# MAKE SURE YOU'RE IN THE IMPROV DIRECTORY
pip install build
python -m build
pip install -e .  # pip install --editable . 

pip install opencv-python-headless ipywidgets ipython scikit-image scikit-learn tqdm pynwb ipyparallel holoviews tensorflow peakutils pims pyqtgraph zarr panda3d zmq pandas qdarkstyle numba

conda install numpy scipy matplotlib zeromq
```

Navigate to the CaImAn repo
```
pip install -e .  # pip install --editable . 
```

For a in-depth tutorial on running _improv_, check out this [how-to guide](https://github.com/draeloslab/wiki/wiki/improv:-A-How%E2%80%90to-Guide).


