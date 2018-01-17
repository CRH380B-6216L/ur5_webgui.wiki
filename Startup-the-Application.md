### Step 1
Make sure your host machine is connected to a network (Network A).

This network is the local network that your device will be connected to.

Insert picture

### Step 2
Connect your UR5 robot to your host machine via an different network (Network B). 

The detailed instruction can be followed [here](http://wiki.ros.org/universal_robot/Tutorials/Getting%20Started%20with%20a%20Universal%20Robot%20and%20ROS-Industrial#Configure_your_hardware).

To test the connection of the robot, you can run:
```bash
ping [Ip.Of.Your.Robot]
```
### Step 3 (for real robot)
Run the following command in the terminal to start the application: 
```bash
roslaunch ur5_webgui ur5_real.launch robot_ip:=Ip.Of.Your.Robot
```
This will establish the connection to your robot and host the application in your Network A.
### Step 3 (for virtual environment)
Run:
```bash
roslaunch ur5_webgui ur5_sim.launch
```
This will start Gazebo application with a virtual UR5 in your machine. Your operates in the application will make effect on this virtual robot.

If gazebo doesn't start correctly, just Ctrl-C and run the command above again.

[Next: Use of application](https://github.com/CRH380B-6216L/ur5_webgui/wiki/Use-of-Application)