# Instructions

First, do all the connection setup steps (in the previous pages). Also remember to set the speed of the robot in the Teach Pendant (until now I have only used between 30-40%). Then:

### 1. Start by setting up the WorkCell's computer.

In the Lab machine:

Start the `roscore` and export the ROS MASTER and IP. Then, launch the camera driver and display both left and right image streams:

```
$ roslaunch point_grey_camera_driver bumblebee.launch
``` 

In two new terminals:

```
$ rosrun image_view image_view image:=/camera/right/image_raw
``` 

```
$ rosrun image_view image_view image:=/camera/leftt/image_raw
```

### 2. Run the vision package on 

In the laptop, remember to export ROS MASTER and ROS IP for every terminal (but do not launch roscore). 

```
$ rosrun red_ball_detection stereo_triangulation
```
Open a new terminal and launch detectors:

```
$ roslaunch red_ball_detection image_detectors.launch
```

(Kalman node is not ready yet)

### Run the Robotics Part:

You can run first the test listeners to check that the ROS network is ok:

```
$ rosrun planner triangulation_listener
```

```
$ rosrun planner collision_listener
```

Then, run first the collision detector and finally the on-line planner:

```
$ rosrun planner collision_detector
``` 

```
$ rosrun planner anytime_planner
```

### Testing the WorkCell:

If you want to test first if the WorkCell is fine, and the path planner actually avoids collisions with the table, the camera post, the computer... Just run the off-line planner and check:

```
$ rosrun planner planner
```