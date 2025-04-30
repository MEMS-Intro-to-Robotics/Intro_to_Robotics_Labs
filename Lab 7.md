# Lab 7: TurtleBot 4 Environmental Setup and Basic SLAM/Navigation

**Instructor:** Dr. Siobhan Oca, PhD  
**Staff Engineer:** Evan Kusa
**Date:** October 17, 2024  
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
   - [Step 1: Remove ROS 2 Iron Auto-Sourcing](#step-1-remove-ros-2-iron-auto-sourcing)  
   - [Step 2: Add Environment Aliases](#step-2-add-environment-aliases)  
   - [Step 3: Install ROS 2 Humble](#step-3-install-ros-2-humble)  
   - [Step 4: Install TurtleBot 4 Packages](#step-4-install-turtlebot-4-packages)  
   - [Step 5: Fix `scan_topic` in TurtleBot Config](#step-5-fix-scan_topic-in-turtlebot-config)  
   - [SLAM Setup and Simulation](#slam-setup-and-simulation)  
   - [Interactive SLAM Mapping](#interactive-slam-mapping)  
   - [Navigation with Saved Map](#navigation-with-saved-map)  
6. [Results and Observations](#results-and-observations)  
7. [Submission Requirements](#submission-requirements)  
8. [Analysis and Questions](#analysis-and-questions)  
9. [Conclusion](#conclusion)  
10. [References](#references)  
11. [Appendix](#appendix)

---

## Introduction

### Overview

In this lab, you will set up your environment for working with the TurtleBot 4 in ROS2. This involves installing ROS2 Humble alongside ROS2 Iron, configuring your environment, and installing the necessary packages. You will launch a SLAM simulation in RViz using the TurtleBot 4 and explore manual teleoperation and autonomous navigation.

### Background

TurtleBot 4 is a personal robot kit widely used in education and research. ROS2 is a framework for developing robot software, with multiple distributions available. In this lab, you'll explore key robotics concepts such as SLAM and localization.

#### SLAM vs Localization

- **SLAM (Simultaneous Localization and Mapping)** is used in unknown environments to build and update maps while tracking position.
- **Localization** uses a known map and tracks the robot’s position using sensor data.

---

## Objectives

### Primary Goal

Set up the TurtleBot 4 simulation environment, create a map using SLAM, and navigate using that map.

### Learning Outcomes

- Install ROS2 Humble alongside Iron.
- Create aliases to switch environments.
- Install TurtleBot 4 simulation packages.
- Launch a TurtleBot 4 simulation with SLAM in RViz.
- Control the robot manually using teleoperation.
- Navigate the robot using a saved SLAM map.
- Save and submit the generated map.

---

## Pre-Lab Preparation

### Readings

- [ROS2 Humble Installation Guide](https://docs.ros.org/en/humble/Installation.html)
- [TurtleBot 4 Documentation](https://turtlebot.github.io/turtlebot4-user-manual/)
- [TurtleBot 3 Quick Start](https://emanual.robotis.com/docs/en/platform/turtlebot3/quick-start/)
- [Introduction to SLAM](https://ouster.com/insights/blog/introduction-to-slam-simultaneous-localization-and-mapping)

### Questions

1. **Integration Challenges:** Predict setup issues with dual ROS2 installations and how to resolve them.
2. **SLAM Applications:** Describe a real-world use case of SLAM outside robotics.
3. **Environmental Limitations:** How could the physical environment affect SLAM accuracy?

---

## Equipment and Software

### Hardware

- Computer with Ubuntu 22.04 (class VM)

### Software

- ROS2 Humble
- Gazebo Fortress
- TurtleBot 4 simulation packages

---

## Lab Procedure

### Step 1: Remove ROS 2 Iron Auto-Sourcing

```bash
sed -i '/source \/opt\/ros\/iron\/setup.bash/d' ~/.bashrc
sed -i '/export LD_LIBRARY_PATH=\$LD_LIBRARY_PATH:\/opt\/ros\/iron\/lib/d' ~/.bashrc
sed -i '/export GZ_SIM_SYSTEM_PLUGIN_PATH=\$GZ_SIM_SYSTEM_PLUGIN_PATH:\/opt\/ros\/iron\/lib/d' ~/.bashrc
sed -i '/source ~\/workspaces\/python_moveit\/install\/setup.bash/d' ~/.bashrc
```

### Step 2: Add Environment Aliases

Append to `~/.bashrc`:

```bash
alias r2iron="source /opt/ros/iron/setup.bash; \
export LD_LIBRARY_PATH=\$LD_LIBRARY_PATH:/opt/ros/iron/lib; \
export GZ_SIM_SYSTEM_PLUGIN_PATH=\$GZ_SIM_SYSTEM_PLUGIN_PATH:/opt/ros/iron/lib; \
source ~/workspaces/python_moveit/install/setup.bash"

alias r2humble="source /opt/ros/humble/setup.bash; export ROS_LOCALHOST_ONLY=1"
```

Add these optional aliases as needed for convenience. (See original lab file.)

Then apply changes:

```bash
source ~/.bashrc
```

### Step 3: Install ROS 2 Humble

#### Set Locale

```bash
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
locale
```

#### Setup Sources

```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install curl -y
```

Add ROS key and repo:

```bash
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] \
http://packages.ros.org/ros2/ubuntu jammy main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

Install:

```bash
sudo apt update
sudo apt upgrade
sudo apt install ros-humble-desktop
```

### Step 4: Install TurtleBot 4 Packages

```bash
sudo apt update && sudo apt install ros-humble-turtlebot4-*
```

### Step 5: Fix `scan_topic` in TurtleBot Config

```bash
sudo find /opt/ros/humble -type f -exec sed -i 's/scan_topic: scan/scan_topic: \/scan/g' {} +
```

---

## SLAM Setup and Simulation

### Set OpenGL Environment Variables

```bash
export MESA_GL_VERSION_OVERRIDE=3.3
export LIBGL_ALWAYS_SOFTWARE=true
```

### Launch Gazebo (Terminal 1)

```bash
r2humble
ros2 launch turtlebot4_ignition_bringup ignition.launch.py world:=maze
```

### Spawn Robot and Launch SLAM (Terminal 2)

```bash
r2humble
ros2 launch turtlebot4_ignition_bringup turtlebot4_spawn.launch.py slam:=true rviz:=true
```

### Bridge Topics (Terminal 3)

```bash
r2humble
ros2 run ros_gz_bridge parameter_bridge \
  /world/maze/model/turtlebot4/link/rplidar_link/sensor/rplidar/scan@sensor_msgs/msg/LaserScan@ignition.msgs.LaserScan \
  --ros-args -r /world/maze/model/turtlebot4/link/rplidar_link/sensor/rplidar/scan:=/scan
```

---

## Interactive SLAM Mapping

### Teleoperate the Robot

Install and run:

```bash
sudo apt install ros-humble-teleop-twist-keyboard
r2humble
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

### Observe and Save Map

Create a directory and save map:

```bash
mkdir ~/turtlebot4_maps
cd ~/turtlebot4_maps
r2humble
ros2 service call /slam_toolbox/save_map slam_toolbox/srv/SaveMap "{name: '<netID>_map'}"
```

---

## Navigation with Saved Map

### Launch Gazebo (Terminal 1)

```bash
r2humble
ros2 launch turtlebot4_ignition_bringup ignition.launch.py world:=maze
```

### Launch Localization and Nav2 (Terminal 2)

```bash
r2humble
ros2 launch turtlebot4_ignition_bringup turtlebot4_ignition.launch.py \
  nav2:=true slam:=false localization:=true rviz:=true world:=maze map:=~/turtlebot4_maps/<netID>_map
```

### Bridge Topics (Terminal 3)

Same command as earlier to bridge `/scan`.

### In RViz

- Use **2D Pose Estimate** to set the robot's initial pose.
- Use **Nav2 Goal** to send navigation targets.
- Optionally use **Publish Point** to echo coordinates.

---

## Results and Observations

### SLAM Results

- Simulation and SLAM launch without errors.
- Robot teleoperates successfully and builds a map in RViz.
- Map saved correctly.

### Navigation Results

- Localization and navigation nodes run smoothly.
- Robot localizes itself and navigates accurately to goals.

### Data to Collect

- Screenshots of mapping and navigation.
- Saved map files (YAML and PGM).
- Logs of any issues or errors.

---

## Submission Requirements

- Upload screenshots of SLAM and navigation in RViz.
- Upload saved map files: `~/turtlebot4_maps/<netID>_map.{pgm,yaml}`
- Brief write-up of your experience and observations.
- Submit everything to your GitLab repo and reference it in Homework 7 PDF.

---

## Analysis and Questions

1. **ROS2 Installation Challenges:** Why is managing dual ROS environments tricky? What can go wrong?
2. **Map Accuracy:** What factors caused poor mapping? How would you improve it?
3. **Autonomous vs Teleop SLAM:** Which is more reliable and why?
4. **Environment Conflicts:** Give an example of a conflict caused by improper ROS2 environment management.
5. **Dynamic SLAM:** What are SLAM’s limits in crowded/dynamic areas? How can it be improved?

---

## Conclusion

### Summary

In this lab, you configured your ROS2 environment to support TurtleBot 4 with SLAM and Nav2. You controlled the robot manually and then navigated it autonomously using a generated map. You also practiced managing multiple ROS2 distributions, a crucial skill in robotics development.

### Future Work

In the next lab, you will begin coding autonomous behavior using Python. This will help you move from GUI-based interaction to scripted robot control.

---

## References

- [ROS2 Humble Documentation](https://docs.ros.org/en/humble/index.html)
- [TurtleBot 4 User Manual](https://turtlebot.github.io/turtlebot4-user-manual/)
- [SLAM Toolbox Guide](https://docs.nav2.org/tutorials/docs/navigation2_with_slam.html)

---

## Appendix

### ROS2, Linux, and Git Reference

Refer to the [Intro to Robotics Reference Guide](https://gitlab.oit.duke.edu/introtorobotics/reference-guide/-/wikis/home) for common ROS2 commands, troubleshooting, and Git usage tips.
```
