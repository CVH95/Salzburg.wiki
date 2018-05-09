# Code Organization

The whole repository is a collection of programs working on different areas and and with different functionalities. All the ROS code to run the application are in ROS\_pkgs. The different packages group all the necessary nodes.

## ur\_caros\_example package:

Used to set the robot in the starting configuration.

## red\_ball\_detection package:

In charge of the vision part:

File list:

- `include/`
     - ObstacleDetection.h
     - Stereopsis.h

- `src/`
     - ObstacleDetection.cpp
     - Stereopsis.cpp
     - detector\_left\_image.cpp
     - detector\_right\_image.cpp
     - triangulation.cpp
- `launch7`
     - image\_detectors.launch

Nodes:
 - `stereo_detector_sinistro`: Left image color-segmentation detector
 - `stereo_detector_destro`: Right image color-segmentation detector
 - `stereo_triangulation`: Receives data from the both above and triangulates the 3D position of the ball based on the image detections.

(Still to add Kalman Filter)

## planner

In charge of the path planning side.

File list:

- `include/`
     - AnytimePlanning.h
     - URRobot.h

- `src/`
     - AnytimePlanning.cpp
     - URRobot.cpp
     - anytime\_planner.cpp
     - backwards.cpp
     - collision_detector.cpp
     - listener\_ball.cpp
     - listener\_coll.cpp
     - planner.cpp
     - test\_collision.cpp

Nodes:

  - `anytime_planner`: Implements the on-line dynamic path planner.
  - `backwards`: To go backwards from q\_goal to q\_start.
  - `collision_detector`: Receives the triangulated coordinates of the ball from the vision nodes and checks for collisions in the path. Returns boolean messages used by the on-line path planner. 
  - `triangulation_listener`: Test node to check if the detection package is working and sending coordinates.
  - `collision_listener`: Test node to check if the collision detector is working.
  - `planner`: Off-line path planning. Just takes into account the WorkStation to plan.
  - `test_collision`: Test program to check if the ball is created and moving inside the WorkCell.

## robot\_state\_monitoring package:

File list:

- `src/`

     - main.cpp

Nodes:

  - `robot_state_monitoring`: Subscribe to `caros_control_msgs::robotState` and displays the state of the robot live.