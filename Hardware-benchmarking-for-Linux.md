This tutorial will go through different benchmarking tests that can be completed to evaluate PC components, mostly CPU and GPU. 

[Here](https://openbenchmarking.org/) is a link to a helpful website with more information on benchmarking and statistics if you want to compare your benchmarking results to public benchmark results.

* Simple GPU benchmarking with `glxgears`
     * FPS should be ~equal to monitor refresh rate. See more info [here](https://askubuntu.com/questions/1046812/how-can-i-tell-how-well-my-graphics-card-performs-on-ubuntu/1046817#1046817)
     * Install it by running `sudo apt install -y mesa-utils`
     * Run the test using `glxgears` command

* Another simple GPU benchmark using `glmark2`
     * Install the package: `sudo apt install glmark2 -y`
     * Run the test using `glmark2` command 
     * At this [link](https://openbenchmarking.org/test/pts/glmark2&eval=8376ce516a95e3ac18e9889c8e18f609eb7bf3c3#metrics), you can compare with public performance metrics from different GPUs and monitor resolutions.

If you want to do more extensive benchmarking (recommended), [Photonix Test Suite](https://www.phoronix-test-suite.com/) is a good automated benchmarking platform that has a lot of tests for analyzing the performance of different hardware and software components. 

More extensive documentation [here](https://github.com/phoronix-test-suite/phoronix-test-suite/blob/master/documentation/phoronix-test-suite.md). 
* Installation instructions: 
1. Download deb file [here](http://phoronix-test-suite.com/releases/repo/pts.debian/files/). Newest version is probably best. 
2. Install deb file `sudo dpkg -i phoronix-test-suite_10.8.4_all.deb`
     * Also may need to install dependencies (only a package called php). Install it with this command `sudo apt install php-xml -y`
3. Verify installation `phoronix-test-suite version`
4. Look at different tests available through the phoronix platform using `phoronix-test-suite list-tests`

Running a test: 
* Install: `phoronix-test-suite install <test_name>`
* Run: `phoronix-test-suite run <test_name>`
* Each time you run a test, it will also ask you to input a unique name for the test results to be stored under (ex: `<test_name><test_data>`)

Saving test results: 
* After each test, there will be an option to look at the results in a web browser as an html file. After you exit that test, you can save the results:
      *  Find the test result id: `phoronix-test-suite list-results`
      *  Copy the result html into a folder to reference later: `phoronix-test-suite result-file-to-html <result_id> ~/link/to/save`

While there are many different benchmarking options depending on what components you are interested in, here are some good baseline tests:
*   **clpeak** (GPU compute)
      * Install: `phoronix-test-suite install clpeak`
      * Run: `phoronix-test-suite run clpeak`
      * Choose `9: Test All Options`
*   **stress-ng** (CPU stress)
      * You can pick and choose which tests to do, but here are some that I chose: `(1) CPU Stress, (3) Memory copying, (6) Vector math, (7) Matrix math, (14) CPU cache, (29) Floating point, (49) Integer math`
*    **sysbench** (CPU/memory)
      * Choose `3: Test All Options` for testing CPU and RAM/Memory
*    **fio** (Disk and I/O)
      * The parameters you choose for this test depend on what kind of reading/writing you want to simulate. 



