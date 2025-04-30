# Lab 5: Creating a URDF for the Universal Robot UR5e with Robotiq 2F-85 Gripper

**Instructor:** Dr. Siobhan Oca, PhD  
**Staff Engineer:** Evan Kusa  
**Date:** September 26, 2024  
**Course:** Introduction to Robotics and Automation | ECE 383 / ME 555 Lab  
**Department:** Thomas Lord Department of Mechanical Engineering and Materials Science  
**University:** Duke University

---

## Table of Contents

1. [Introduction](#1-introduction)  
2. [Objectives](#2-objectives)  
3. [Pre-Lab Preparation](#3-pre-lab-preparation)  
4. [Equipment and Software](#4-equipment-and-software)  
5. [Lab Procedure](#5-lab-procedure)  
    - [Part 1: UR5e and Gripper URDF Setup](#51-part-1-ur5e-and-gripper-urdf-setup)  
    - [Part 2: MoveIt Setup Assistant](#52-part-2-moveit-setup-assistant)  
6. [Results and Observations](#6-results-and-observations)  
7. [Analysis and Questions](#7-analysis-and-questions)  
8. [Conclusion](#8-conclusion)  

---

## Introduction

### Overview

In this lab, you’ll integrate a UR5e robotic arm with a Robotiq 2F-85 gripper using ROS 2 and MoveIt. You’ll create a Unified Robot Description Format (URDF) file and use the MoveIt Setup Assistant to configure the robot for motion planning and visualization in RViz.

### Background

URDF is an XML-based format for describing robot models in ROS. It defines links, joints, sensors, and visuals for simulation and control. MoveIt provides the planning and control tools for manipulating robot arms and grippers, making it essential for motion planning and trajectory execution.

---

## Objectives

### Primary Goal

Create and modify a URDF for the UR5e and configure it using MoveIt to include the Robotiq 2F-85 gripper.

### Learning Outcomes

- Understand URDF structure and syntax.
- Use MoveIt Setup Assistant to configure a robot.
- Integrate an end-effector into a robot model.
- Visualize and simulate a robot using RViz.

---

## Pre-Lab Preparation

### Readings

- [URDF Tutorial (ROS 2 Iron)](https://docs.ros.org/en/iron/Tutorials/Intermediate/URDF/URDF-Main.html)  
- [MoveIt Setup Assistant Tutorial](https://moveit.picknik.ai/main/doc/examples/setup_assistant/setup_assistant_tutorial.html)  
- [MoveIt Documentation](https://moveit.picknik.ai/main/index.html)

### Questions

1. What is the role of URDF in robot simulation and control?
2. How is the Robotiq 2F-85 gripper integrated into a URDF model?
3. What challenges might arise when adding new hardware to a URDF?
4. What visual cues in RViz help you debug URDF issues?

---

## Equipment and Software

### Hardware

- Computer or VM with Ubuntu 22.04

### Software

- ROS 2 Iron Irwini  
- MoveIt  
- RViz  
- URDF & Xacro dependencies

---

## Lab Procedure

---

### 🧩 Part 1: UR5e and Gripper URDF Setup

#### 1. Create the Workspace and Package

```bash
mkdir -p ~/workspaces/ur5e_robotiq/src
cd ~/workspaces/ur5e_robotiq/src
ros2 pkg create --build-type ament_cmake --license BSD-3-Clause ur_robotiq_description
cd ur_robotiq_description
mkdir urdf
```

#### 2. Configure `package.xml`

Add these dependencies:

```xml
<exec_depend>robotiq_description</exec_depend>
<exec_depend>ur_description</exec_depend>
```

#### 3. Configure `CMakeLists.txt`

Make sure it installs the URDF directory:

```cmake
install (
  DIRECTORY urdf
  DESTINATION share/${PROJECT_NAME}
)
```

#### 4. Download URDF and Xacro Files

From the GitLab repository [URDF Tutorial](https://gitlab.oit.duke.edu/introtorobotics/urdf_tutorial), download and place the following in the `urdf/` folder:

- `ur5e_urdf.xacro`
- `robotiq_2f_85_urdf.xacro`
- `ur5e_robotiq_2f_85_urdf.xacro`
- `joint_limits.yaml`
- `robotiq_gripper.ros2_control.xacro`

#### 5. Build the Package

```bash
cd ~/workspaces/ur5e_robotiq
rosdep install --from-paths src --ignore-src -r -y
colcon build
source ~/.bashrc
source install/setup.bash
```

#### 6. Visualize the URDF

##### UR5e Only

```bash
export UR5E_DESCRIPTION_PATH=~/workspaces/ur5e_robotiq/src/ur_robotiq_description/urdf/ur5e_urdf.xacro
ros2 launch urdf_tutorial display.launch.py model:=$UR5E_DESCRIPTION_PATH
```

##### Gripper Only

Edit `robotiq_2f_85_urdf.xacro`:

```xml
<xacro:property name="gripper_only" value="true"/>
```

Rebuild and visualize:

```bash
colcon build
source install/setup.bash
ros2 launch urdf_tutorial display.launch.py model:=$ROBOTIQ_DESCRIPTION_PATH
```

##### Combined URDF (UR5e + Gripper)

Change `gripper_only` to `false`:

```xml
<xacro:property name="gripper_only" value="false"/>
```

Rebuild and visualize:

```bash
export COMBINED_URDF_PATH=~/workspaces/ur5e_robotiq/src/ur_robotiq_description/urdf/ur5e_robotiq_2f_85_urdf.xacro
ros2 launch urdf_tutorial display.launch.py model:=$COMBINED_URDF_PATH
```

In RViz:
- Set Fixed Frame: `world`
- Use the Joint State Publisher to move the robot

---

### ⚙️ Part 2: MoveIt Setup Assistant

#### 1. Start MoveIt Setup Assistant

```bash
ros2 launch moveit_setup_assistant setup_assistant.launch.py
```

- Load `ur5e_robotiq_2f_85_urdf.xacro`

#### 2. Configure MoveIt

Complete the steps:

- Generate Self-Collision Matrix  
- Add Virtual Joint (`world_to_base`)  
- Create Planning Groups:
  - `ur5e_arm` → base: `base_link`, tip: `wrist_3_link`
  - `robotiq_gripper` → include all gripper links  
- Add Poses: `ready_pose`, `open_gripper`, `close_gripper`  
- Set End Effector to `robotiq_gripper`  
- Add Controllers for both arm and gripper  
- Generate and save the MoveIt config package: `ur5e_moveit_config`

#### 3. Build and Launch the MoveIt Demo

```bash
cd ~/workspaces/ur5e_robotiq
colcon build --packages-select ur5e_moveit_config
source install/setup.bash
ros2 launch ur5e_moveit_config demo.launch.py
```

---

## Results and Observations

### Expected Outcomes

- Robot visualizes in RViz with attached gripper
- Motion planning interface responds to poses
- Gripper opens/closes using GUI

### Deliverables

- Screenshots:
  - UR5e with gripper in RViz
  - Ready, open, and closed poses
  - Self-collision matrix clear
- Upload your `ur_robotiq_description` package to GitLab

---

## Analysis and Questions

### Data Analysis

- Did your URDF load and simulate as expected?
- Were all parts correctly oriented and linked?
- Did MoveIt execute planned motions?

### Questions

1. How did adding the gripper affect the robot’s kinematics?
2. How would you replace the gripper with another end-effector?
3. Why is accurate collision geometry critical in URDF?
4. What were the most common URDF mistakes you made and how did you fix them?

### Discussion Points

- Why is URDF modularity useful in robotics projects?
- What are the benefits and drawbacks of visual simulation in RViz?
- What best practices would you recommend when building complex robot models?

---

## Conclusion

### Summary

You created and visualized a composite URDF for the UR5e and Robotiq gripper, then configured it using MoveIt. This lab emphasized URDF structure, hardware integration, and simulation within ROS 2.

### Future Work

In upcoming labs, you’ll:
- Add sensors and collision objects
- Simulate tasks in Gazebo
- Explore real-time trajectory planning and control