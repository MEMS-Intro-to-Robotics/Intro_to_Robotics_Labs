# Lab 3: Exploring ROS2 Topics and Services

**Instructor:** Dr. Siobhan Oca, PhD  
**Staff Engineer:** Evan Kusa  
**Date:** September 12, 2024  
**Course:** Introduction to Robotics and Automation | ECE 383/ME 555 Lab  
**Department:** Thomas Lord Department of Mechanical Engineering and Materials Science  
**University:** Duke University

---

## Table of Contents

1. [Introduction](#1-introduction)  
2. [Objectives](#2-objectives)  
3. [Pre-Lab Preparation](#3-pre-lab-preparation)  
4. [Equipment and Software](#4-equipment-and-software)  
5. [Lab Procedure](#5-lab-procedure)  
    - [Step 1: Install and Start turtlesim](#51-step-1-install-and-start-turtlesim)  
    - [Step 2: Move the Turtle with the Keyboard](#52-step-2-move-the-turtle-with-the-keyboard)  
    - [Step 3: Publish Commands with a Script](#53-step-3-publish-commands-with-a-script)  
    - [Step 4: Use ROS2 Services for Multiple Turtles](#54-step-4-use-ros2-services-for-multiple-turtles)  
6. [Results and Observations](#6-results-and-observations)  
7. [Analysis and Questions](#7-analysis-and-questions)  
8. [Conclusion](#8-conclusion)  
9. [References](#9-references)  
10. [Appendix: Troubleshooting](#10-appendix-troubleshooting)  

---

## Introduction

### Overview

In this lab, you will control a turtle in the `turtlesim` simulation environment using ROS2 topics and services. This hands-on activity will reinforce your understanding of ROS2 communication tools and the difference between asynchronous (topics) and synchronous (services) operations.

### Background

ROS2 provides structured communication between nodes through topics, services, and actions. This lab focuses on topics and services, using the `turtlesim` simulator to visualize and verify your commands.

---

## Objectives

### Primary Goal

By the end of this lab, you should be able to:

- Control a turtle in `turtlesim` using ROS2 topics and services.
- Automate these commands using shell scripts.
- Control multiple turtles and distinguish behavior using service calls.

---

## Pre-Lab Preparation

### Readings

- [ROS2 Iron Tutorials Index](https://docs.ros.org/en/iron/index.html)
- Review Lab 2 notes on nodes, topics, and services.

### Questions

1. What are ROS2 topics and services used for? Provide example scenarios for each.
2. Describe the process of publishing to a topic in ROS2. Why is this important?
3. What ROS2 commands help list active topics and services? How do they aid debugging?

---

## Equipment and Software

### Hardware

- Virtual Machine (VM) with Ubuntu 22.04

### Software

- ROS2 Iron Irwini (pre-installed)
- `turtlesim` package

---

## Lab Procedure

### Step 1: Install and Start turtlesim

```bash
source /opt/ros/iron/setup.bash
sudo apt update
sudo apt install ros-iron-turtlesim
ros2 pkg executables turtlesim
ros2 run turtlesim turtlesim_node
```

You should see a turtle appear in the simulation window.

### Step 2: Move the Turtle with the Keyboard

```bash
ros2 run turtlesim turtle_teleop_key
```

Use arrow keys to manually move the turtle.

---

### Step 3: Publish Commands with a Script

#### Create a Shell Script

```bash
mkdir -p ~/workspaces/<your_workspace>/src/<your_repo>/scripts
cd ~/workspaces/<your_workspace>/src/<your_repo>/scripts
code turtleletter.sh
```

#### Sample Script

```bash
#!/usr/bin/env bash
ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 2.0}, angular: {z: 0.0}}" --once
sleep 1
ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.0}, angular: {z: 1.5}}" --once
sleep 1
ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 2.0}, angular: {z: 0.0}}" --once
```

Make it executable:

```bash
chmod +x turtleletter.sh
./turtleletter.sh
```

Modify this to draw the first letter of your name.

---

### Step 4: Use ROS2 Services for Multiple Turtles

#### Spawn a New Turtle

```bash
ros2 service call /spawn turtlesim/srv/Spawn \
  "{x: 1.0, y: 1.0, theta: 0.0, name: 'turtle2'}"
```

#### Change Pen Colors

```bash
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen \
  "{r: 255, g: 0, b: 0, width: 5, off: 0}"

ros2 service call /turtle2/set_pen turtlesim/srv/SetPen \
  "{r: 0, g: 0, b: 255, width: 5, off: 0}"
```

#### Control Each Turtle

```bash
ros2 run turtlesim turtle_teleop_key \
  --ros-args --remap /turtle1/cmd_vel:=/turtle2/cmd_vel
```

#### Create a New Script

Name it `turtleletterstwo.sh`, and include:

- Commands to spawn `turtle2`
- Pen color changes
- Separate movements for both turtles drawing two letters of your name

---

## Results and Observations

### Expected Results

- `turtleletter.sh` draws the first letter of your name
- `turtleletterstwo.sh` uses two turtles, each drawing one letter in a different color

### Data Collection

- Terminal output of running the script
- Screenshot of turtlesim with letters drawn
- Screenshot of your Git repo showing committed scripts

---

## Analysis and Questions

1. What were the challenges of publishing messages to topics?
2. Compare using topics vs. services in ROS2 — how does it change your control strategy?
3. How did shell scripting help automate your workflow?
4. How did Git version control improve your development process?
5. What would you do differently next time to improve your scripts?

---

## Conclusion

### Summary

In this lab, you:

- Practiced using ROS2 topics and services.
- Controlled one and multiple turtles in `turtlesim`.
- Automated turtle movement with shell scripts.
- Used Git to manage and submit your code.

### Future Work

Explore:

- ROS2 actions for long-running tasks
- Writing your own ROS2 publisher and service nodes in Python

---

## References

- [ROS2 Iron Documentation](https://docs.ros.org/en/iron/index.html)
- [Turtlesim GitHub Repository](https://github.com/ros/ros_tutorials/tree/iron/turtlesim)
- [Turtlesim Tutorials](https://github.com/ros/ros_tutorials/tree/iron/turtlesim/tutorials)

---

## Appendix: Troubleshooting

### Common Issues

#### ROS2 Not Found

```bash
source /opt/ros/iron/setup.bash
```

#### Command Not Working

Check active topics or services:

```bash
ros2 topic list
ros2 service list
```

#### Script Permission Error

```bash
chmod +x turtleletter.sh
```

#### Wrong Topic Name

Verify with:

```bash
ros2 topic list
```