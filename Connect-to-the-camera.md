# Connect to the camera

The BumbleBee 2 stereo camera uses FireWire interface to output data. To be able to use it, it requires to set the WorkCell's computer as the MASTER of the ROS network. To do that, follow the steps.

### On the WorkCell's computer:

Run roscore and check ROS\_MASTER\_URI:

```sh
$ roscore
ROS_MASTER_URI=http://<IP>:11311/
```

IP should be 192.168.100.52 (that of the workcell)

Then, export URI and IP:

```sh
$ export ROS_MASTER_URI=http://192.168.100.52:11311/
$ export ROS_IP=192.168.100.52
```
### On the laptop:

Export URI and IP (THIS HAS TO BE DONE FOR ANY NEW TERMINAL USED TO RUN ROS COMMANDS). IP here is that of the laptop.

```sh
$ export ROS_MASTER_URI=http://192.168.100.52:11311/
$ export ROS_IP=192.168.100.25
```
There is a .sh script to do that faster in /ROS\_pkgs directory. To run it:

```sh 
$ . ROS_pkgs/export_master.sh
```
Use `.` instead of `./` to execute it to tell the system that you want these changes to be applied in the current terminal.

### To connect to the camera:

##### 1. Install the camera driver (WorkCell's computer):

```sh
$ sudo apt install ros-kinetic-pointgrey-camera-driver
```

##### 2. Launch the driver in the WorkCell's computer:

```sh
$ source /opt/ros/kinetic/setup.bash
$ roscore
```

New terminal

```sh
$ roslaunch pointgrey_camera_driver bumblebee.launch
```

### Visualizing the streaming (any computer in the ROS network):

Run first `rostopic list` to check if topics launched on Lab computer can be seen in the laptop (URI configuration). 

```sh
$ rostopic list      (look for the following two:) 

/camera/right/image_raw
/camera/left/image_raw
```

Then, run `image_view` to see images:

```sh
$ rosrun image_view image_view image:=/camera/right/image_raw
$ rosrun image_view image_view image:=/camera/left/image_raw
```

