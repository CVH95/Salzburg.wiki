# Connect to the Robot

```sh
$ sudo vim /etc/hosts
```

1. Add workcell and robot IP:

```
192.168.100.52    WC2
192.168.100.2     UR2
```

2. Disable WiFi and creare ethernet connection with static IP address:

```
Name: roviWorkcell
IP: 192.168.100.25
Netmask: 255.255.255.0
Gateway: -
```

3. Check IP and ping both the robot and the workcell's computer

```sh
$ hostname -I
$ ping 192.168.100.52
$ ping 192.168.100.2
```

4.  Edit .xml IP parameters in the file `caros_universalrobot_param.xml`. Add the IPs of the robot and your laptop 

```sh
$ source /opt/ros/kinetic/setup.bash
$ source catkin_ws/devel/setup.bash
$ vim catkin_ws/src/caros/hwcomponents/caros_universalrobot/launch/caros_universalrobot_param.xml

device_ip = 192.168.100.2
callbacl_ip = 192.168.100.25
```
5. Start roscore:

```sh
$ roscore
```
6. Open new terminal and launch test example:

```sh
$ roslaunch caros_universalrobot simple_demo_using_move_ptp.test
```