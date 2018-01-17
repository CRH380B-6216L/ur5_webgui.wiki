### Enter to the application
Get an another device (PC, laptop, tablet, smartphone or whatever) connected to Network A, open web browser and go to [http://hostname-of-machine-in-networkA:8000/ur5_webgui]

![photo5978810904185253151](https://user-images.githubusercontent.com/18010316/35039192-64ce9fb6-fb7d-11e7-844f-484022ad2874.jpg)

### Login
Use default username `admin` and password `admin` to log in the system.

You can modify `ur5_webgui/www/data/auth.json` to change the user data.

### Move the robot and add waypoint
Insert picture

Move the robot with interactive marker or the joint slider, and click 'Plan and Execute'.This will drive the robot to the goal state defined before.

[This video](https://youtu.be/iIB0xDJjZNA) shows how it works.

If the robot moved correctly, you will be able to add this waypoint into the list by clicking 'Add Wapoint'. You can name the waypoint in the textbox aside.

However, if an emergency stop or a protective stop is triggered, you will have to reset the robot on its HCI control. Adding waypoint will also not be allowed until the robot is unlocked and the goal state is executed successfully again.

### Move the robot to previously-added waypoint
Click the waypoint button with waypoint name to move the robot immediately to the specified waypoint.

You can also click 'Run All Waypoints' to let the robot move to each waypoint in order.

### Save and load waypoints' list
You can save and load the waypoint list to/from local file. 

When there are one or more waypoints in the list, you will be able to click "Save waypoints" button to save the waypoint list to an external JSON file.

You can also click on "Load waypoints" button, select this file to upload. This will load the waypoints' data in this file.

**Please note** Loading from local file will overwrite all waypoints you have made!