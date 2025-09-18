This guide is intended to help set up and run an _improv_ experiment. _improv_ and its required modules should already be installed on the lab's designated _improv_ PC workstation. If it's not, please checkout the [_improv_ Wiki guide](https://github.com/draeloslab/wiki/wiki/improv) for installation instructions. 

## Setting up environments
1. Open Terminal
2. Change the directory to directory housing all of the repos, I use a "Code" directory and run the `improv_setup.sh` script. This will set the necessary Python paths and will activate the _improv_ conda environment.

   
   ![improv setup1](https://github.com/user-attachments/assets/e5c053ea-74df-4cab-bbb9-11deca257a24)
   ```
   cd Desktop/Code/improv
   source improv_setup.sh
   ```
   or, you can do it one line: 
   ```
   source Desktop/Code/improv/improv_setup.sh
   ```
3. Open a second terminal window and run the `pstim_setup.sh` script.
   
   ![pstims etup 2](https://github.com/user-attachments/assets/68ccf461-da4d-4f98-bf6c-f6f3c17a7e34)

   ```
   cd ../pandastim
   source pstim_setup.sh
   ``` 
   or, you can do it one line: 
   ```
   source ../pandastim/pstim_setup.sh
   ```
4. To access the codebase, go to the respective terminal window and type the command `code .` and this will open the codebase of that directory.

__NOTE__: You can toggle back and forth between different terminal windows with __ALT + 1__ (or whatever number window you are trying to access)

## Setting up an _improv_ experiment

### Setting up Microscope computer's connection
It is good practice to set up the Microscope computer's image acquisition process before running _improv_. 
#### _Brucker2P_
__Experiment Run__

On the Microscope PC:
1. On the task bar, search for "Anaconda"
2. Double click and open up an Anaconda prompt terminal
3. Inside the terminal, enter:
   ```
   conda activate improv
   cd bruker2P_control 
   ```
4. (On the _improv_ PC) Set up an _improv_ experiment (see below [section](#setup-improv))
5. To start imaging, enter
   ```
   python streaming/ZMQ_Stream.py
   ```
6. To stop imaging, hit __Q__ on keyboard. 

#### _Scanbox_
__Test Connection__

On the Microscope PC:

1. Navigate to `Github/scanbox/notebooks` and open `test_connection.m` in MATLAB
2. (On the _improv_ PC) Set up an _improv_ experiment (see below [section](#setup-improv))
3. Run file (__NOTE__: You should expect to see some images on _improv_ if the connection is established and _improv_ is set up correctly. You can ignore the color distortion of the images displayed on the _improv_ GUI)

__Experiment Run__

1. Restart MATLAB and Scanbox (i.e. close all lingering windows)
2. Start Scanbox
3. Select "rolling" as plug-in on Scanbox GUI
4. (On the _improv_ PC) Set up an _improv_ experiment (see below [section](#setup-improv))
5. To start imaging, click "Focus" button on Scanbox GUI
6. To stop imaging, click "Abort" button on Scanbox GUI

<a id="setup-improv"></a>
### Setting up _pandastim_ and _improv_
On the _improv_ PC:

Once you have set up your conda environments and have created two terminal windows, you are ready to start an experiment. 

<u> _pandastim_ Terminal Window<u>
```
python experiments/improv.py
```
This will open a large black window for displaying stimuli. Drag this window to the stimulus monitor. This window simply waits for input from _improv_. 

<u>_improv_ Terminal Window<u>

Before running anything, make sure that you are in the correct git branch. In our case, we will be using the branch corresponding to the microscope we are using: `brucker2p` or `scanbox`. To change branches, simply enter the command
```
git checkout brucker2p
```
This will automatically change branches, or will let you know that you already in the branch.
Next, you'll need to change to the `experiments/` lab-specific folder to run the desired experiment. 
```
cd experiments/savier # or /burgess
improv run live_spots.yaml
```
This will open both a GUI and a TUI. There are four files within the _improv_ repo that are important for running experiments:

__`live_spots.yaml`__
This YAML file contains the details about the experiment. This is where we choose which Actors will be in play (e.g. swapping out a BayesOpt optimizer for Random Sampling). For now, there shouldn't be too much that needs to be modified. The location of actors is specifically for your desired experiment. For example, more general actors will be located in the `demos/live/actors` folder whereas the more custom actors (lab-specific actors) will be in the `experiments/LAB/actors` folder. 

__`gen_stim.py`__
This Python script generates the stimulus parameter space. Here, you can define each stimulus parameter and the specific initial stimuli set you wish to initialize your experiment with. 

__`live_caiman_params.yaml`__
This YAML file contains the parameters needed for the calcium imaging analysis. Here, you can set the parameters that are specific for a particular desired experiment.

__`bayesopt_params.yaml`__
This YAML file contains the parameters needed for the Bayesian Optimization model. Here, you can set the parameters that are specific for a particular desired experiment (e.g. how many stimuli parameters and their range, the Gaussian Process kernel parameters, etc.)  

### Running an _improv_ experiment

There are four commands you can use in the TUI: `setup`, `run`, `stop`, `quit`. `setup` begins the setup process and you must wait until all Actors are ready before entering the `run` command. 

![tui](https://github.com/user-attachments/assets/8e7c063f-7843-49bb-960f-64f2e019888e)

__NOTE__: When you begin an _improv_ run, a `global.log` is created. This is an important document that lets you track any errors/updates from the experiment run. To follow along, you can setup a third terminal window and enter the _improv_ repo and change the directory to the `demos/live` folder and run the command
```
tail -f global.log
```
This will open the tail end of the log file. It is good practice to save the log file in its respective output folder. 

### Ending an _improv_ experiment
#### _improv_
When you are ready to end the experiment, enter the `stop` command. During this process, data will be saved and stored in the output folder. Before entering the `quit` command, ensure that the data has been saved.

__NOTE__: _improv_ requires an output folder with an initialization file to run, however, each time you run, it will overwrite any existing output folder. To prevent this, run the `reset_output.sh` script. This will rename your output folder with a date and dataset number tag (e.g. output_052925_ds1 for the first dataset of 05/29/25 experiments), save the global log file, and will create a new output folder that is ready for the next experiment run. 
```
source ../../reset_output.sh
```

#### _pandastim_
There are a couple of ways to exit out of the _pandastim_ stimulus display window: 
1. Navigate to the _pandastim_ terminal window and hit __CTRL + C__ twice to quit the program, OR
2. Navigate to the _pandastim_ terminal window and hit __CTRL + Z__ and then `kill #` (# corresponds to the process number)


## Tips
### Things to check: 
* Always good to make sure the correct IP addresses and port numbers are listed in these scripts. We're working with two PC's so making sure the appropriate IP address is listed is essential. Here we will be looking at two scripts (_pandastim_'s `experiments/improv.py` and _improv_'s `demos/live/live_spots.yaml`) 
  * For _pandastim_, open the `experiments/improv.py` script and ensure that the IP address listed in line 16 matches your designated _improv_ PC's IP address.
    ```
    pstim_comms = {“topic”: “stim”, “port”: “####”, “ip”: r”tcp://##.##.##.###:”
    ```
    And make sure that the port number here matches the port number listed in the _improv_ `demos/live/live_spots.yaml` "Stimulus" section. 
    <img width="532" alt="Screenshot 2025-05-29 at 2 39 10 PM" src="https://github.com/user-attachments/assets/cb38039f-a3cd-4d06-a134-b7a0b4c1a229" />

  * For _improv_, open the `experiments/LAB/live_spots.yaml` script and enter the IP address of the __microscope__ computer under the "Acquirer" section. 

    <img width="667" alt="Screenshot 2025-05-29 at 2 29 42 PM" src="https://github.com/user-attachments/assets/14e3f373-67c3-40a4-aa81-0c80e9294036" />

### Potential Errors and Fixes
* A good practice is "cleaning up" between experiments using the command `improv cleanup`. This command will kill any lingering processes. It's especially useful if _improv_ "exits dirtily," which sometimes occurs when processes aren't closing properly (not a huge concern). 
  * NOTE: Sometimes this command, however, stalls out. If that happens, simply hit __CTRL + C__ to stop the command. Then run the command `sudo pkill improv` to forcefully kill the _improv_ process. This should be a last resort.
* Sometimes, the redis-server must be reset. Occasionally, the `improv cleanup` will resolve this, but other times you can use the command `sudo /etc/init.d/redis-server stop` 

NOTE: If you run into _any_ error that you are unsure about, please contact Anjali Shankar (anjshnkr), Paula Wu (paulawu), or Anne Draelos (adraelos) 

