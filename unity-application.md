## Set up and Launch
* Display or attach a printed copy of [Hiro.png](https://github.com/xiaozhuchacha/AOG_AR/blob/master/Hiro.png) on the robot. The front camera on the Hololens will recognize this AR marker and track the position of it relative to the Hololens.
* Set up your development environment and tools with this [guide](https://developer.microsoft.com/en-us/windows/mixed-reality/install_the_tools).
* In Unity, modify the `ARUWP Marker` component under `Managers` object to reflect the actual size of the AR marker.
* Build the application and deploy it to Hololens by following the steps below "Export the project from Unity to Visual Studio" in this [guide](https://developer.microsoft.com/en-us/windows/mixed-reality/holograms_101).
* Note: this application is made for a Rethink Baxter dual arms robot, and the AR marker is displayed on the head display. If the marker position or robot model is different, please modify `SensorDisplay.cs` to take into account the offsets.

## How to use
* Face the marker and start the unity application on Hololens. Hololens will now track the position of the AR tag, and also get updates of the robot states from ROS.
* You can click on buttons next to the robot to display/hide various robot information (force on the gripper, bottle tracking image from Kinect, TF coordinates, the And-Or graph (AOG) representing the robot's knowledge base etc.).
* You can parse the AOG into a action sequence, or modify the AOG to teach robot new actions. 