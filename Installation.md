## Prerequisites
The system have to meet the following requirements before using this application:
- A host machine (PC, laptop, server or whatever) with Ubuntu 14.04 and ROS indigo or higher installed
- The UR5 runs 3.x version of software, or gazebo installed (for virtual environment)

## Installation
Copy the command lines below to the terminal to install this application.
```sh
sudo apt-get install ros-$ROS_DISTRO-rosbridge-server
sudo apt-get install ros-$ROS_DISTRO-tf2-web-republisher
sudo apt-get install ros-$ROS_DISTRO-universal-robot
cd ~/catkin_ws/src
git clone https://github.com/ThomasTimm/ur_modern_driver.git
git clone https://github.com/tork-a/roswww.git
git clone https://github.com/CRH380B-6216L/rwt_ros.git
git clone https://github.com/CRH380B-6216L/visualization_rwt.git 
git clone https://github.com/CRH380B-6216L/ur5_webgui.git 
cd ..
catkin_make
```
**Explanation:**
The dependencies *rosbridge-server*, *tf2-web-republisher* and *universal-robot* are installed via apt-get tool. If ROS is correctly installed, the variable $ROS_DISTRO will be automatically replaced with its value and the packages will be installed.

Then you go to the Catkin workspace and download the source of this application and its dependencies. If the workspace path is different, you should change it to its exact location in your machine.

Finally, `catkin_make` build up the application and its dependencies with their codes and you will be able to run or launch them.

[Next: Start up the application](https://github.com/CRH380B-6216L/ur5_webgui/wiki/Startup-the-application)