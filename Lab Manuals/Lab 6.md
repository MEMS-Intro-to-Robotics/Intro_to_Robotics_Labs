# Lab 6: Robotic Manipulation with MoveIt2 and Gazebo

**Instructor:** Dr. Siobhan Oca, PhD  
**Staff Engineer:** Evan Kusa
**Date:** October 1, 2024  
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
    - [Step 1: VM Maintenance and Setup](#51-step-1-vm-maintenance-and-setup)  
    - [Step 2: Setup and Initial Code Acquisition](#52-step-2-setup-and-initial-code-acquisition)  
    - [Step 3: Launch Simulation Environment](#53-step-3-launch-simulation-environment)  
    - [Step 4: Moving the Yellow Block](#54-step-4-moving-the-yellow-block)  
    - [Step 5: Spawning Additional Blocks](#55-step-5-spawning-additional-blocks)  
    - [Step 6: Stacking the Blocks](#56-step-6-stacking-the-blocks)  
    - [Step 7: Testing and Refinement](#57-step-7-testing-and-refinement)  
6. [Results and Observations](#6-results-and-observations)  
7. [Analysis and Questions](#7-analysis-and-questions)  
8. [Conclusion](#8-conclusion)  
9. [References](#9-references)  
10. [Appendix](#10-appendix)  

---

## Introduction

### Overview

In this lab, you will enhance your skills in robotic manipulation and motion planning by using MoveIt2 and Gazebo to control a UR5e robotic arm equipped with a Robotiq 2F-85 gripper. The main task is to program the robot to pick up and stack three colored blocks (green, red, and blue) in a specific order within the simulation environment. Initially, you will be provided with a starter script that moves the robot over a block and returns to a set position without grabbing or placing the block. You are expected to modify this script to complete the task by integrating gripper control and precise motion planning.

### Background

Robotic manipulation involves controlling robotic arms and grippers to interact with objects in the environment. MoveIt2 is a powerful motion planning framework in ROS2 that allows for complex path planning and execution. Gazebo provides a realistic simulation environment where robots can interact with virtual objects under physics constraints. Understanding how to integrate these tools is essential for developing advanced robotic applications that can transition from simulation to real-world deployment.

---

## Objectives

### Primary Goal

The primary goal of this lab is to develop a motion planning strategy to stack multiple blocks using the UR5e robotic arm and Robotiq 2F-85 gripper in a Gazebo simulation environment.

### Learning Outcomes

- Utilize MoveIt2 with Python to control a UR5e robotic arm equipped with a Robotiq 2F-85 gripper.
- Modify provided Python scripts to perform specific manipulation tasks.
- Spawn and manipulate objects within the Gazebo simulation environment.
- Develop and execute a motion planning strategy to stack multiple blocks.
- Understand the challenges involved in precise robotic manipulation and how to address them.

---

## Pre-Lab Preparation

### Readings

- [MoveIt2 Tutorial](https://moveit.picknik.ai/main/doc/tutorials/tutorials.html)  
  *Note: The MoveIt2 Python interface we are using in this lab is **NOT** the official one provided by PickNik. This is for C++ reference only.*

- [MoveIt2 Python Interface Tutorial (pymoveit2)](https://github.com/AndrejOrsula/pymoveit2)

- [Gazebo Simulation with ROS2](https://gazebosim.org/docs/fortress/getstarted/)

### Questions

1. **MoveIt2 Motion Planning Pipeline:** Describe the key components of a MoveIt2 motion planning pipeline in Python. How does MoveIt2 leverage ROS2 topics, services, and actions to accomplish motion planning?
2. **Robotiq Gripper Integration:** Explain the control flow of the Robotiq 2F-85 gripper in ROS2, from sending a gripper command to executing the grasping action. Which ROS2 nodes and interfaces are involved in the process?
3. **Spawning Objects in Gazebo:** How do ROS2 services enable the spawning of objects in Gazebo? Discuss the interaction between the Gazebo simulation and ROS2, focusing on physics and sensor data.
4. **Handling Multiple Sequential Tasks:** When modifying motion planning code to handle multiple sequential tasks, how can you ensure synchronization between the different stages of the task? Discuss how ROS2 action servers and feedback mechanisms could be used to handle such scenarios.
5. **Challenges in Stacking Objects:** What challenges might arise when stacking multiple objects in a simulated environment, considering factors like control timing, physics, and sensor feedback? How can adjusting simulation parameters (e.g., physics properties in Gazebo) mitigate these issues?

---

## Equipment and Software

### Hardware

- Computer with Ubuntu Jammy (22.04) configured as per Lab 1 guidelines or access to lab computers.

### Software

- ROS2 Iron with Gazebo and MoveIt2 installed (as per Lab 1 instructions).
- Access to the lab GitLab repository containing the workspace and initial code.

---

## Lab Procedure

### Step 1: VM Maintenance and Setup

```bash
sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y
sudo apt autoclean
```

Add to your `.bashrc`:

```bash
echo 'export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/ros/iron/lib' >> ~/.bashrc
echo 'export GZ_SIM_SYSTEM_PLUGIN_PATH=$GZ_SIM_SYSTEM_PLUGIN_PATH:/opt/ros/iron/lib' >> ~/.bashrc
source ~/.bashrc
```

---

### Step 2: Setup and Initial Code Acquisition

#### Clone and build pymoveit2:

```bash
cd ~/workspaces/
git clone git@gitlab.oit.duke.edu:introtorobotics/pymoveit2.git ~/workspaces/pymoveit2_ws
cd ~/workspaces/pymoveit2_ws
rosdep update
rosdep install --from-paths src --ignore-src -r -y 
colcon build
source install/setup.bash
```

Add to `.bashrc` (optional):

```bash
echo 'source ~/workspaces/pymoveit2_ws/install/setup.bash' >> ~/.bashrc
source ~/.bashrc
```

#### Clone lab workspace:

```bash
git clone git@gitlab.oit.duke.edu:introtorobotics/lab6ws.git ~/workspaces/lab6ws
cd ~/workspaces/lab6ws
```

#### Replace `$HOME` in URDF file:

```bash
sed -i "s|\$HOME|$(eval echo ~$USER)|g" ~/workspaces/lab6ws/src/ur_robotiq_description/urdf/ur5e_robotiq_2f_85_urdf.urdf
```

#### Build workspace:

```bash
rosdep update
rosdep install --from-paths src --ignore-src -r -y
colcon build
source install/setup.bash
```

#### Review the starter script:

```bash
code ~/workspaces/lab6ws/src/ur5e_motion_planning/ur5e_motion_planning/example_motion.py
```

---

### Step 3: Launch Simulation Environment

```bash
ros2 launch ur5e_moveit core_system.launch.py
```

Verify:

- Gazebo opens and shows the yellow block.
- RViz shows the UR5e robot.
- No errors appear in the terminal.

---

### Step 4: Moving the Yellow Block

#### Run the starter script:

```bash
ros2 run ur5e_motion_planning example_motion
```

#### Create a new script:

1. Copy and modify the example script to include gripper open/close and position control.
2. Add it to `setup.py`:

```python
entry_points={
    'console_scripts': [
        'example_motion = ur5e_motion_planning.example_motion:main',
        'move_yellow_block = ur5e_motion_planning.move_yellow_block:main',
    ],
},
```

3. Rebuild:

```bash
colcon build --symlink-install
source install/setup.bash
```

4. Run:

```bash
ros2 run ur5e_motion_planning move_yellow_block
```

---

### Step 5: Spawning Additional Blocks

```bash
ign service -s /world/empty_world/create \
--reqtype ignition.msgs.EntityFactory \
--reptype ignition.msgs.Boolean \
--timeout 5000 \
--req "sdf_filename: \"${HOME}/workspaces/lab6ws/src/ur5e_moveit/worlds/red_block.sdf\", name: \"red_block\""

# Repeat for green and blue
```

To reset a block, delete it in Gazebo and rerun the command.

---

### Step 6: Stacking the Blocks

1. Write a new script to pick and stack two blocks on a third.
2. Add it to `setup.py`, build, and run:

```bash
ros2 run ur5e_motion_planning your_new_stacking_script
```

---

### Step 7: Testing and Refinement

- Run the stacking script multiple times.
- Log observations.
- Adjust pose goals and gripper timing for better performance.

---

## Results and Observations

### Expected Results

- The robot correctly moves and places the yellow block.
- Blocks are successfully stacked using a custom script.
- Integration of MoveIt2 and Gazebo is functional.

### Data Collection

- Screenshots of robot actions.
- Terminal logs.
- Documentation of errors and fixes.

---

## Analysis and Questions

### Data Analysis

- Was stacking successful and repeatable?
- Was gripper control reliable?
- Did simulation physics cause problems?

### Questions

(Repeated from pre-lab — answer all five.)

---

## Conclusion

### Summary

You used ROS2, MoveIt2, and Gazebo to program the UR5e arm and Robotiq gripper for pick-and-place and stacking. You learned how to modify motion planning scripts, control the gripper, and coordinate robotic tasks in simulation.

### Future Work

- Add sensors for perception-based planning.
- Simulate real-time obstacle avoidance.
- Test in Gazebo with dynamic objects and noisy data.

---

## References

- [MoveIt2 Tutorial](https://moveit.picknik.ai/main/)
- [pymoveit2 Interface](https://github.com/AndrejOrsula/pymoveit2)
- [Gazebo Fortress Documentation](https://gazebosim.org/docs/fortress/getstarted/)

---

## Appendix

### FAQs

Includes:
- What is a ROS2 workspace?
- What is `rosdep`?
- What does `colcon build` do?
- Why use `--symlink-install`?
- Why source the workspace?
- What is a URDF?
- What is a launch file?
- How does Gazebo integrate with ROS2?
- What is `ign service`?
- How does motion planning work in MoveIt2?

(Refer to original document for full text.)

---

### Python Help: Using `pymoveit2`

#### Initialize Node

```python
def initialize_node():
    rclpy.init()
    return Node("your_node_name")
```

#### Setup MoveIt2 and Gripper

```python
moveit2 = MoveIt2(
    node=node,
    joint_names=joint_names,
    base_link_name="ur5e_base_link",
    end_effector_name="ur5e_tool0",
    group_name="ur5e_arm"
)

gripper = GripperInterface(
    node=node,
    gripper_joint_names=["robotiq_85_left_knuckle_joint"],
    open_gripper_joint_positions=[0.0],
    closed_gripper_joint_positions=[0.8],
    gripper_group_name="robotiq_gripper"
)
```

#### Use MoveIt2

```python
moveit2.move_to_configuration(joint_goal)
moveit2.wait_until_executed()

moveit2.move_to_pose(position, orientation, cartesian=False)
moveit2.wait_until_executed()
```

#### Gripper Control

```python
gripper.open()
gripper.wait_until_executed()

gripper.close()
gripper.wait_until_executed()
```

---

### Spawning SDF Objects

Sample SDF:

```xml
<?xml version="1.0" ?>
<sdf version="1.6">
  <model name="block_4">
    <pose>-0.5 0 0.05 0 0 0</pose>
    <link name="link">
      <collision name="collision">
        <geometry>
          <box><size>0.05 0.05 0.05</size></box>
        </geometry>
      </collision>
      <visual name="visual">
        <geometry>
          <box><size>0.05 0.05 0.05</size></box>
        </geometry>
        <material>
          <ambient>0.7 0.7 0.2 1</ambient>
          <diffuse>0.7 0.7 0.2 1</diffuse>
        </material>
      </visual>
    </link>
  </model>
</sdf>
```

Spawn it:

```bash
ign service -s /world/empty/create \
--reqtype ignition.msgs.EntityFactory \
--reptype ignition.msgs.Boolean \
--timeout 5000 \
--req 'sdf_filename: "/home/your_username/gazebo_models/box_model.sdf", name: "yellow_block"'
```

---

### Troubleshooting

- **Gripper not working:** Check node status and topic names.
- **Block not picked up:** Check alignment, collision properties.
- **Simulation is slow/crashing:** Lower physics fidelity or simplify visuals.
