This ROS package uses an external C++ library for TCP communication with Hololens: [tacopie](https://github.com/Cylix/tacopie). It also uses a custom ROS package(action_manager) for controlling a Rethink Baxter dual arms robot. You can find the package and how to use it [here](https://github.com/xiaozhuchacha/OpenBottle/wiki/Robot-Control).

### How to run
* In `startConnection()` function in `send_to_hololens.cpp`, change the IP address to match the address of your Hololens. 
* `cd` to your catkin workspace
* build the package with `catkin_make` and source the workspace setup file
* Run `rosrun send_to_hololens send_to_hololens` to connect to Hololens