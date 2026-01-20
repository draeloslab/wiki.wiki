You can store data on Turbo, which is particularly useful if you need to access it from a computing cluster like Great Lakes. All of the data you access should be stored on Turbo, the Great Lakes home directory should only be for used for temporary storage. 

Data should be uploaded to the Draelos lab directory which you can access using the following instructions. You should upload your files to turbo using [Globus](https://www.globus.org/). 

For small files, you can upload directly into the browser. First, you will have to log into globus with your UMich login. Once you get there, click on the tab on the left titled File Manager. Under Collection, choose "Umich ARC Non-Sensitive Turbo Volume Collection". Under path, choose "/umms-adraelos/". You should see different project folders under this directory. Make a new project folder and go into it. Then, click the upload button and choose the files you would like to upload from your local directory. 

For larger files, you may get the error "Request entity too large". If you run into this issue, you will have to install Globus Connect Personal onto your local desktop computer and upload the files through there. Use the instructions outlined [here](https://docs.globus.org/globus-connect-personal/install/linux/) to install this. 
To run it, go into your terminal and run `cd globusconnectpersonal-x.y.z` where x.y.z is the version number you downloaded. Then run `./globusconnectpersonal` to launch the software. A window should pop up that looks like this: 

<img width="324" height="201" alt="image" src="https://github.com/user-attachments/assets/22f957c9-1ac5-40f1-90a3-e9e9859f35fc" />

When you see this, press the connect button. In your browser, open Globus and navigate to the File Manager tab. Press the button with two arrows to transfer data between collections. 

<img width="1348" height="482" alt="image" src="https://github.com/user-attachments/assets/8beeda04-def9-4d6a-aa9e-370991f7575b" />

When you set up GCP, you assigned the data on your local desktop to a certain collection name. Select that collection on the left side, and navigate to the path of the file you would like to upload. On the right side, again choose the collection "UMich ARC Non-Sensitive Turbo Volume Collection" and the path "/umms-adraelos/". Find and click on the folder for your project. Once you are in the correct directories in both locations, select the file you would like to upload and click the start button on the left side. This will initiate the transfer process, which you can monitor in the Activity tab on the left. Once the data transfer is done, the condition of the task will say "SUCCEEDED".