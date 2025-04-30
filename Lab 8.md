# Lab 8: Autonomous Navigation and Exploration with TurtleBot 4 in ROS2

**Professor:** Dr. Siobhan Oca, PhD  
**Staff Engineer:** Evan Kusa  
**Date:** November 5, 2024  
**Course:** *Introduction to Robotics and Automation | ECE 383/ME 555 Lab*  
**Department:** Thomas Lord Department of Mechanical Engineering and Materials Science  
**University:** Duke University  

---

## Table of Contents

1. [Introduction](#introduction)  
2. [Objectives](#objectives)  
3. [Pre-Lab Preparation](#pre-lab-preparation)  
4. [Equipment and Software](#equipment-and-software)  
5. [Lab Procedure](#lab-procedure)  
   - [Step 1: Set Up a ROS2 Python Package](#step-1-set-up-a-ros2-python-package)  
   - [Step 2: Write a Script to Navigate to a Point](#step-2-write-a-script-to-navigate-to-a-point)  
   - [Step 3: Test the Script](#step-3-test-the-script)  
   - [Step 4: Navigate to Random Points](#step-4-navigate-to-random-points)  
   - [Step 5: Plan Your Exploration Strategy](#step-5-plan-your-exploration-strategy)  
   - [Step 6: Implement Autonomous Exploration](#step-6-implement-autonomous-exploration)  
6. [Results and Observations](#results-and-observations)  
7. [Submission Requirements](#submission-requirements)  
8. [Analysis and Questions](#analysis-and-questions)  
9. [Discussion Points](#discussion-points)  
10. [Conclusion](#conclusion)  
11. [References](#references)  
12. [Appendix](#appendix)  

---

## Introduction

### Overview

Building upon the foundational skills from Lab 7, this lab focuses on programming the TurtleBot 4 to navigate autonomously using Python in ROS2. You'll write scripts to command the robot to specific coordinates, generate random goals, and implement basic autonomous exploration.

### Background

Autonomous navigation combines perception, localization, mapping, and path planning to enable robots to operate without human control. The ROS2 Navigation Stack (Nav2) provides tools to implement this functionality. It’s widely used in warehouse automation, search and rescue, and service robotics.

---

## Objectives

### Primary Goal

Program the TurtleBot 4 to autonomously navigate and explore a simulated environment using ROS2 Python nodes.

### Learning Outcomes

- Set up a ROS2 Python package and write ROS2 Python nodes.
- Use Nav2 to send goals to a robot.
- Navigate to specified and random points on a map.
- Develop an autonomous exploration script based on map data.
- Understand frontier-based exploration and goal planning.

---

## Pre-Lab Preparation

### Readings

- [ROS2 Navigation Stack Documentation](https://docs.nav2.org/)
- [Writing a Simple ROS2 Python Node](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html)
- [TurtleBot 4 Documentation](https://turtlebot.github.io/turtlebot4-user-manual/)
- [Introduction to Autonomous Exploration Strategies](https://www.frontiersin.org/articles/10.3389/frobt.2020.00148/full)

### Questions

1. **Path Planning Fundamentals**: How does Nav2 use sensor data and maps to plan paths?
2. **Random Navigation Goals**: What factors must be considered to ensure safety and feasibility when generating random navigation goals?
3. **Autonomous Exploration**: Research and describe one algorithm (e.g., Frontier-based Exploration) and how it might be implemented on TurtleBot 4.

---

## Equipment and Software

### Hardware

- Computer running Ubuntu 22.04  
  - Either the class VM or a lab computer

### Software

- ROS2 Humble
- TurtleBot 4 packages
- Python 3
- ROS2 Navigation Stack
- NumPy

---

## Lab Procedure

### Prerequisite

You must have completed Lab 7 and have TurtleBot 4 SLAM and simulation working in ROS2 Humble.

---

### Step 1: Set Up a ROS2 Python Package

```bash
mkdir -p ~/workspaces/turtlebot4_ws/src
cd ~/workspaces/turtlebot4_ws
colcon build
source install/setup.bash

cd src
ros2 pkg create --build-type ament_python turtlebot4_nav --dependencies rclpy geometry_msgs nav2_msgs nav_msgs sensor_msgs turtlebot4_navigation
```

---

### Step 2: Write a Script to Navigate to a Point

Create the file:

```bash
cd ~/workspaces/turtlebot4_ws/src/turtlebot4_nav
touch turtlebot4_nav/navigate_to_point.py
```

Paste in the following Python script:

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import PoseStamped
from turtlebot4_navigation.turtlebot4_navigator import TurtleBot4Navigator

def main(args=None):
    rclpy.init(args=args)
    node = Node('navigate_to_point')
    navigator = TurtleBot4Navigator()
    navigator.undock()

    goal_pose = PoseStamped()
    goal_pose.header.frame_id = "map"
    goal_pose.pose.position.x = 1.0
    goal_pose.pose.position.y = 1.0
    goal_pose.pose.orientation.z = 0.0
    goal_pose.pose.orientation.w = 1.0

    navigator.startToPose(goal_pose)

    while not navigator.isTaskComplete():
        rclpy.spin_once(node, timeout_sec=1.0)

    node.get_logger().info("Navigation task complete.")
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

Make it executable:

```bash
chmod +x turtlebot4_nav/navigate_to_point.py
```

Update `setup.py`:

```python
entry_points={
    'console_scripts': [
        'navigate_to_point = turtlebot4_nav.navigate_to_point:main',
    ],
},
packages=['turtlebot4_nav'],
```

Build the package:

```bash
cd ~/workspaces/turtlebot4_ws
colcon build
```

---

### Step 3: Test the Script

Set environment variables (each terminal):

```bash
export MESA_GL_VERSION_OVERRIDE=3.3
export LIBGL_ALWAYS_SOFTWARE=true
```

Start simulation:

```bash
r2humble
ros2 launch turtlebot4_ignition_bringup ignition.launch.py world:=maze
```

In a second terminal (SLAM + Navigation):

```bash
r2humble
ros2 launch turtlebot4_ignition_bringup turtlebot4_spawn.launch.py slam:=true rviz:=true nav2:=true
```

In a third terminal (bridge Gazebo scan topic):

```bash
r2humble
ros2 run ros_gz_bridge parameter_bridge \
  /world/maze/model/turtlebot4/link/rplidar_link/sensor/rplidar/scan@sensor_msgs/msg/LaserScan@ignition.msgs.LaserScan \
  --ros-args -r /world/maze/model/turtlebot4/link/rplidar_link/sensor/rplidar/scan:=/scan
```

In a fourth terminal, run your script:

```bash
r2humble
source ~/workspaces/turtlebot4_ws/install/setup.bash
ros2 run turtlebot4_nav navigate_to_point
```

---

### Step 4: Navigate to Random Points

Modify the script:

```python
import random
from turtlebot4_navigation.turtlebot4_navigator import TurtleBot4Directions

x_random = random.uniform(-2.0, 2.0)
y_random = random.uniform(-2.0, 2.0)

goal_pose = navigator.getPoseStamped([x_random, y_random], TurtleBot4Directions.NORTH)
```

Rebuild and re-run:

```bash
cd ~/workspaces/turtlebot4_ws
colcon build
source install/setup.bash
ros2 run turtlebot4_nav navigate_to_point
```

---

### Step 5: Plan Your Exploration Strategy

Research options such as:

- Frontier-based Exploration
- Wall-following
- Random Walk

Decide on how your robot should decide where to go next.

---

### Step 6: Implement Autonomous Exploration

Create a new script:

```bash
touch turtlebot4_nav/autonomous_explore.py
```

Use this template:

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from nav_msgs.msg import OccupancyGrid, Odometry
from turtlebot4_navigation.turtlebot4_navigator import TurtleBot4Navigator, TurtleBot4Directions
import numpy as np

class AutonomousExplorer(Node):
    def __init__(self):
        super().__init__('autonomous_explorer')
        self.navigator = TurtleBot4Navigator()

        if self.navigator.getDockedStatus():
            self.get_logger().info("Undocking...")
            self.navigator.undock()

        self.create_subscription(OccupancyGrid, 'map', self.map_callback, 10)
        self.create_subscription(Odometry, 'odom', self.odom_callback, 10)

        self.map_data = None
        self.odom_data = None
        self.timer = self.create_timer(1.0, self.exploration_loop)

    def map_callback(self, msg):
        self.map_data = msg

    def odom_callback(self, msg):
        self.odom_data = msg

    def exploration_loop(self):
        # Your exploration logic goes here
        pass

def main(args=None):
    rclpy.init(args=args)
    explorer = AutonomousExplorer()
    rclpy.spin(explorer)
    explorer.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

Build and run:

```bash
colcon build
source install/setup.bash
ros2 run turtlebot4_nav autonomous_explore
```

---

## Results and Observations

### Expected Results

- **Specific Point Navigation:** TurtleBot reaches fixed goal.
- **Random Goal Navigation:** TurtleBot moves to random positions safely.
- **Autonomous Exploration:** TurtleBot builds a map of the environment over time.

### Data Collection

- Screenshots or videos of mapping and navigation
- Saved maps from exploration

---

## Submission Requirements

- `navigate_to_point.py` and `autonomous_explore.py` (with comments)
- Screenshots or videos of behavior
- A brief report describing:
  - Implementation choices
  - Observations and outcomes
  - Answers to analysis questions

Include these in your Homework 8 PDF submission.

---

## Analysis and Questions

1. **Autonomous Navigation Implementation**
   - How does your script interface with the Nav2 stack?
   - What problems did you encounter?

2. **Random Point Generation**
   - How did you ensure points were safe and valid?

3. **Autonomous Exploration Strategy**
   - What method did you use? Was it effective?
   - What would you improve?

4. **Algorithm Choice**
   - Why did you choose your method?
   - How does it compare to others?

5. **Handling Dynamic Environments**
   - How would your system respond to changing conditions?
   - What improvements could you make?

---

## Discussion Points

Autonomous exploration requires balancing map completeness, efficiency, and robustness. Robots must make decisions with incomplete information and unreliable sensors.

**Discuss:** What are the main challenges in dynamic environments? How can strategies adapt to real-world uncertainty and limitations?

---

## Conclusion

### Summary

You transitioned from GUI-based teleoperation to scripted autonomous navigation. By programming ROS2 Python nodes, you learned how to use the Navigation Stack, generate goals, and explore environments algorithmically.

### Future Work

You’ll continue developing more advanced robotic behaviors, including dynamic path planning, obstacle avoidance, and learning-based decision-making.

---

## References

- [ROS2 Navigation Docs](https://docs.nav2.org/)
- [TurtleBot 4 User Manual](https://turtlebot.github.io/turtlebot4-user-manual/)
- [SLAM Toolbox](https://docs.nav2.org/tutorials/docs/navigation2_with_slam.html)

---

## Appendix

### Reference Guide

For ROS2, Linux, and Git help, visit the [Intro to Robotics Reference Guide](https://gitlab.oit.duke.edu/introtorobotics/reference-guide/-/wikis/home). It includes:

- ROS2 workspace management
- Git commands
- Troubleshooting tips
- Common Gazebo and simulation fixes