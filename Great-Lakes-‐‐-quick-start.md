* The Great Lakes Slurm cluster is a campus-wide computing cluster that serves the broad needs of researchers across the university
* Members of Draelos lab may use this resource to perform high computing tasks such as deep learning and/or to process large data with the help of [turbo storage](https://its.umich.edu/advanced-research-computing/storage/turbo)
* To access Great Lakes, request Anne or one of the RA staffs to add you to the adraelos arc admin group at [portal.arc.umich.edu](http://portal.arc.umich.edu/)
* Homepage: https://greatlakes.arc-ts.umich.edu/pun/sys/dashboard
* Find the official Great Lakes cheat sheet [here](https://arc.umich.edu/wp-content/uploads/sites/4/2020/05/Great-Lakes-Cheat-Sheet.pdf)

## Get started
* One of the easiest way to get started is to create a VS Code session at this [link](https://greatlakes.arc-ts.umich.edu/pun/sys/dashboard/batch_connect/sys/bc_vscode_server/session_contexts/new)
* This can also be accessed through ‘Interactive Apps’ -> ‘Visual Studio Code’
* Ensure that the ‘Slurm account’ selected is ‘adraelos0’
* To perform deep learning projects, you may select ‘Partition’ as ‘spgpu’. (For handling large data, ‘largemem’ will be more ideal).
* Number of cores, Memory, Number of GPUs can be provided as needed. For example, 12, 100GB and 1.
* To transfer files with the Great lakes cluster or to run a batch job, refer to the cheat sheet above.

## Tips
* If you’re accessing GL through terminal, you may begin a session with a command as follows:
    * `salloc --account adraelos0 --time=00-02:00:00 --partition=spgpu --nodes=1 --gres=gpu:1 --ntasks-per-node=8`
    * Refer to cheatsheet for the explanation of this command and for other command line arguments
* Remember to load the necessary modules before executing scripts
    * `module load cuda cudnn`
* Here are some useful commands to remember
    * delete job: `scancel <job-id>`
    * see all jobs: `sq <user-id>`
    * file transfer: `scp '/path/to/local/file' <uniqname>@greatlakes-xfer.arc-ts.umich.edu:'/path/to/gl/file/'`
* Some useful Linux commands to remember
    * check ram memory: `free -h`
    * check gpu: `nvidia-smi`
    * check cores: `lscpu`

## Tracking resource usage on GL 
It is useful to track the amount of resources being used on computing platforms like Great Lakes. This will allow you to monitor spending and is also useful in determining the settings (number of hours, number of cores, memory, etc.) required for specific computing tasks. 

[Great Lakes User Guide](https://documentation.its.umich.edu/arc-hpc/greatlakes/user-guide)

* The following information in specific can be found in the [FAQs](https://documentation.its.umich.edu/node/5145) of the user guide.

* <img width="879" height="558" alt="Screenshot 2025-08-21 at 2 52 49 PM" src="https://github.com/user-attachments/assets/5cdaf4b4-073b-4626-875b-5775c812b602" />

* (use `sreport -help` command for more info or go to [sreport documentation](https://slurm.schedmd.com/sreport.html)

* Example of accessing total utilization by user (from specified start date): 

* <img width="622" height="148" alt="Screenshot 2025-08-21 at 2 57 15 PM" src="https://github.com/user-attachments/assets/2668b1b9-29a6-48ac-a115-cc91d7abda49" />

* Each GL home directory has a memory limit of 80 GB so they recommend you only store temporary files in your home directory. You can check how much space you have available in your home directory using the following command: `home-quota -u riritani` 

* <img width="620" height="31" alt="Screenshot 2025-08-21 at 3 00 17 PM" src="https://github.com/user-attachments/assets/672b045d-11da-4379-8654-76db509ff393" />

[Resource Management Portal](https://portal.arc.umich.edu/projects)

* You can also track research usage across platforms (Armis2, GreatLakes, Lighthouse) and Storage (Data Den, Turbo) for the Advanced Research Computing (ARC) admin groups you are a part of using the Research Management Portal (RMP). 
    * Note: Only project admin will be able to allocate resources but you can still monitor it as a member of the group.

[Slurm User Guide](https://documentation.its.umich.edu/arc-hpc/slurm-user-guide)
* The following information is also available [here](https://documentation.its.umich.edu/node/5079). 
* There is supplemental information on Slurm Compute Resources and Accounting [here](https://docs.google.com/document/d/1NUZLtSXEwwUkyxp-2RkPMYEMsWJCYHmlyAklzSQQM4g/edit?tab=t.0).

* <img width="685" height="355" alt="Screenshot 2025-08-21 at 3 05 34 PM" src="https://github.com/user-attachments/assets/31adf16e-fe66-4b22-935e-b834429ae739" />

* This will give you a better idea of how many resources you should be requesting for different tasks. 

* Example output: 
* <img width="586" height="360" alt="Screenshot 2025-08-21 at 3 05 59 PM" src="https://github.com/user-attachments/assets/89c6a23c-2e71-4cb2-a434-bb765ba932fe" />
