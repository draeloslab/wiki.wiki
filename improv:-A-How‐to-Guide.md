# _improv_: A How-to Guide
This guide is intended to help set up and run an _improv_ experiment. _improv_ and its required modules should already be installed on the lab's designated _improv_ PC workstation. If it's not, please checkout the [_improv_ Wiki guide](https://github.com/draeloslab/wiki/wiki/improv) for installation instructions. 

## Setup
1. Open Terminal
2. Change the directory to the "Code" directory and run the `improv_setup.sh` script. This will set the necessary Python paths and will activate the _improv_ conda environment.

   ![improv setup-2](https://github.com/user-attachments/assets/32cc11d2-4df0-42ee-8810-a75903c9f2d6)

3. Open a second terminal window and run the `pstim_setup.sh` script.

   ![pstim setup](https://github.com/user-attachments/assets/4ddfe96d-1346-498c-a9fb-3288d6c8953d)
4. To access the codebase, go to the respective terminal window and type the command `code .` and this will open the codebase of that directory.

__NOTE__: You can toggle back and forth between different terminal windows with ALT + 1 (or whatever number window you are trying to access)
 

### Things to check: 
* Always good to make sure the correct IP addresses and port numbers are listed in these scripts. We're working with two PC's so making sure the appropriate IP address is listed is essential. Here we will be looking at two scripts (_pandastim_'s `experiments/improv.py` and _improv_'s `demos/live/live_spots.yaml`) 
  * For _pandastim_, open the `experiments/improv.py` script and ensure that the IP address listed in line 16 matches your designated _improv_ PC's IP address.
    ```
    pstim_comms = {“topic”: “stim”, “port”: “####”, “ip”: r”tcp://10.##.##.###:”
    ```
    And make sure that the port number here matches the port number listed in the _improv_ `demos/live/live_spots.yaml` "Stimulus" section. 
    <img width="532" alt="Screenshot 2025-05-29 at 2 39 10 PM" src="https://github.com/user-attachments/assets/cb38039f-a3cd-4d06-a134-b7a0b4c1a229" />

  * For _improv_, open the `demos/live/live_spots.yaml` script and enter the IP address of the __microscope__ computer under the "Acquirer" section. 

    <img width="667" alt="Screenshot 2025-05-29 at 2 29 42 PM" src="https://github.com/user-attachments/assets/14e3f373-67c3-40a4-aa81-0c80e9294036" />

## Running


