This tutorial will go through different benchmarking tests that can be completed to evaluate GPU/CPU/memory PC components. 

[Here](https://openbenchmarking.org/) is a link to a helpful website with more information on benchmarking and statistics if you want to compare your benchmarking results to public benchmark results.

* Simple GPU Benchmarking with `glxgears`
     * FPS should be ~equal to monitor refresh rate. See more info [here](https://askubuntu.com/questions/1046812/how-can-i-tell-how-well-my-graphics-card-performs-on-ubuntu/1046817#1046817)
     * Install it by running `sudo apt install -y mesa-utils`
     * Run the test using `glxgears` command

* Another simple GPU benchmark using `glmark2`
     * Install the package: `sudo apt install glmark2 -y`
     * Run the test using `glmark2` command 
     * At this [link](https://openbenchmarking.org/test/pts/glmark2&eval=8376ce516a95e3ac18e9889c8e18f609eb7bf3c3#metrics), you can compare with public performance metrics from different GPUs and monitor resolutions.


