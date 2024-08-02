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