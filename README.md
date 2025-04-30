# Introduction to Robotics and Automation – Lab Series  
ECE 383 / ME 555 | Duke University  
Thomas Lord Department of Mechanical Engineering and Materials Science  

**Instructor:** Dr. Siobhan Oca, PhD  
**Staff Engineer:** Evan Kusa  

---

## Overview

This repository contains a sequence of hands-on labs developed for Duke University's *Introduction to Robotics and Automation* course. The labs are structured to build foundational skills in ROS2, robot simulation, manipulation, and autonomous navigation using tools such as MoveIt2, Gazebo, and the TurtleBot 4 platform.

All labs are designed for Ubuntu 22.04 with ROS2 Iron or Humble, and use GitLab for version control and collaboration.

---

## Repository Structure

Each lab is contained in a separate Markdown file and includes instructions, code snippets, analysis questions, and troubleshooting guides. Supplemental scripts and packages should be added under a `src/` directory and linked within each lab as needed.

---

## Prerequisites

- A Linux environment with Ubuntu 22.04 (VM or local)
- ROS2 Iron Irwini and ROS2 Humble (as applicable)
- Access to GitLab and a configured SSH key
- Gazebo Fortress and TurtleBot 4 packages
- Python 3.10+, Colcon build system
- Basic Git command line proficiency

---

## Lab Index

### Lab 1: VM and Git Setup with Scavenger Hunt
- Set up your ROS2 virtual machine (VM)
- Install ROS2 and configure Git
- Complete a Git-based scavenger hunt to build familiarity with version control

### Lab 2: Introduction to ROS2
- Complete the ROS2 Iron beginner tutorials
- Understand ROS2 core concepts: nodes, topics, services, and parameters
- Use `turtlesim` to demonstrate communication between nodes

### Lab 3: Exploring ROS2 Topics and Services
- Use `turtlesim` to publish commands and spawn multiple turtles
- Create scripts that automate turtle movement using topics and services
- Visualize and test multi-turtle coordination

### Lab 4: Writing Publisher and Subscriber Nodes in ROS2
- Set up a ROS2 workspace and create custom Python nodes
- Implement a publisher–intermediate–subscriber communication chain
- Practice debugging and inspecting live node behavior

### Lab 5: URDF Creation for UR5e + Robotiq Gripper
- Construct and visualize a complete URDF model of the UR5e with Robotiq 2F-85 gripper
- Configure MoveIt using the Setup Assistant
- Explore modular robot description techniques

### Lab 6: Robotic Manipulation with MoveIt2 and Gazebo
- Use MoveIt2 and pymoveit2 to plan and execute robotic pick-and-place tasks
- Modify motion planning scripts for stacking colored blocks
- Integrate gripper control and simulation testing in Gazebo

### Lab 7: TurtleBot 4 SLAM and Navigation Setup
- Dual-install ROS2 Iron and Humble
- Launch TurtleBot 4 in Gazebo with SLAM
- Save and reuse maps for navigation tasks

### Lab 8: Autonomous Navigation with TurtleBot 4
- Write ROS2 Python nodes to command navigation goals
- Generate and execute random goals
- Implement simple autonomous exploration strategies

### Lab 9: A* Path Planning in ROS2
- Implement the A* algorithm for TurtleBot 4
- Plan optimal paths based on occupancy grids
- Evaluate and improve path planning performance in simulation

---

## How to Use

Each lab includes:

- **Instructions:** Step-by-step procedures
- **Pre-Lab Questions:** To guide preparation
- **Scripts:** Sample code (included in `scripts/` or `src/` as needed)
- **Submission Requirements:** Clearly marked deliverables
- **Troubleshooting:** Common errors and fixes

Be sure to follow all GitLab submission instructions in each lab and commit your work regularly.

---

## Recommended Resources

- [ROS2 Documentation (Iron & Humble)](https://docs.ros.org/)
- [MoveIt2 Tutorials](https://moveit.picknik.ai/)
- [TurtleBot 4 Documentation](https://turtlebot.github.io/turtlebot4-user-manual/)
- [Gazebo Documentation](https://gazebosim.org/)
- [GitLab Docs](https://docs.gitlab.com/)
- [Intro to Robotics Reference Guide (Duke)](https://gitlab.oit.duke.edu/introtorobotics/reference-guide/-/wikis/home)

---

## Contact

For technical support or lab issues, please contact:

- Dr. Siobhan Oca – *siobhan.oca@duke.edu*  
- Evan Kusa – *evan.kusa@duke.edu*

