# Lab 2: Introduction to ROS2

**Instructor:** Dr. Siobhan Oca, PhD  
**Staff Engineer:** Evan Kusa  
**Date:** September 5, 2024  
**Course:** Introduction to Robotics and Automation | ECE 383/ME 555 Lab  
**Department:** Thomas Lord Department of Mechanical Engineering and Materials Science  
**University:** Duke University

---

## Table of Contents

1. [Introduction](#introduction)  
2. [Objectives](#objectives)  
3. [Pre-Lab Preparation](#pre-lab-preparation)  
4. [Equipment and Software](#equipment-and-software)  
5. [Lab Procedure](#lab-procedure)  
   - [Part 1: Complete ROS2 Iron Tutorials](#part-1-complete-ros2-iron-tutorials)  
   - [Part 2: Capture Screenshots](#part-2-capture-screenshots)  
6. [Results and Observations](#results-and-observations)  
7. [Analysis and Questions](#analysis-and-questions)  
   - [Questions](#questions)  
   - [Discussion Points](#discussion-points)  
8. [Conclusion](#conclusion)  
9. [References](#references)  
10. [Appendix: Troubleshooting](#appendix-troubleshooting)

---

## Introduction

### Overview

In this lab, you will gain hands-on experience with the basics of ROS2 by completing beginner-level tutorials. These exercises will build foundational knowledge necessary for managing robot software using ROS2 Iron.

### Background

ROS2 (Robot Operating System 2) is a flexible framework for building robot software. It provides essential tools and libraries for developing distributed robotic applications. ROS2 Iron, released in 2023, offers improved real-time performance, security, and modularity.

---

## Objectives

### Primary Goal

By the end of this lab, you should be able to:

- Complete the official ROS2 Iron beginner tutorials.
- Understand fundamental ROS2 concepts: nodes, topics, services, and parameters.

---

## Pre-Lab Preparation

### Readings

- [ROS2 Iron Irwini Release Notes](https://docs.ros.org/en/iron/Releases/Release-Iron-Irwini.html)

### Questions

1. What is the role of nodes in ROS2, and why are they fundamental to the ROS2 architecture?
2. How do topics facilitate communication between nodes in ROS2? Provide a real-world example.
3. Explain the difference between services and actions in ROS2. When would you use each?
4. How do parameters enhance the flexibility of a ROS2 node? Give a concrete example.

> 💡 **Note:** ROS2 Iron was already installed in Lab 1. Do **not** reinstall it.

---

## Equipment and Software

### Hardware

- Virtual Machine with Ubuntu 22.04 (from Lab 1)

### Software

- ROS2 Iron (pre-installed)
- Python 3 (pre-installed)

---

## Lab Procedure

### Part 1: Complete ROS2 Iron Tutorials

Work through the following official beginner tutorials:

- [Configuring ROS2 Environment](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html)
- [Introducing Turtlesim](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Introducing-Turtlesim/Introducing-Turtlesim.html)
- [Understanding ROS2 Nodes](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html)
- [Understanding ROS2 Topics](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html)
- [Understanding ROS2 Services](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html)
- [Understanding ROS2 Parameters](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html)

> 🛠 **Reminder:** Do not reinstall ROS2 or Git. They are already set up on your VM.

### Part 2: Capture Screenshots

You must include the following screenshots in your submission:

- A screenshot of manually moving the turtle in `turtlesim`.
- A screenshot showing two turtles in the simulation.

---

## Results and Observations

### Expected Results

- Successful completion of the ROS2 Iron tutorials.
- Working `turtlesim` simulation demonstrating ROS2 topics and services.

### Data Collection

- Include the required screenshots showing turtle movement and multi-turtle setup.

---

## Analysis and Questions

### Questions

1. What challenges did you encounter during the tutorials, and how did you resolve them?
2. Explain how nodes communicate using topics in ROS2. Reference an example from the `turtlesim` tutorial.
3. When is it preferable to use a service over a topic? Give an example from the lab.
4. How do parameters improve the reusability of ROS2 nodes? Provide an example from the parameter tutorial.

### Discussion Points

- Best practices for managing nodes and topic communications.
- Advantages of services vs. topics in specific applications.
- How parameters contribute to flexible node behavior.
- Strategies for debugging ROS2 environments effectively.

---

## Conclusion

### Summary

In this lab, you:

- Explored the core features of ROS2 Iron.
- Learned about nodes, topics, services, and parameters.
- Practiced with the `turtlesim` simulation to reinforce key concepts.

### Future Work

In upcoming labs, you will:

- Write your own ROS2 Python nodes.
- Launch and control TurtleBot simulations.
- Begin integrating perception and navigation features.

---

## References

- [ROS2 Iron Documentation](https://docs.ros.org/en/iron/index.html)
- [GitLab Documentation](https://docs.gitlab.com/)

---

## Appendix: Troubleshooting

> 🔍 **Note:** Try to solve problems independently first. If you seek help, be prepared to explain what you attempted.

### Common Issues

#### ROS2 Installation

- **Issue:** `ros2` not found  
  **Solution:**
  ```bash
  source ~/.bashrc
  which ros2
  ```

- **Issue:** Missing packages  
  **Solution:**
  ```bash
  sudo apt update
  sudo apt install <missing-package>
  ```

#### Command Line Errors

- **"Command not found"**  
  → Check your spelling, or if the binary is installed and on your `PATH`.

- **"Permission denied"**  
  → Use `chmod +x <script.sh>` if running a script, or check file permissions:
  ```bash
  ls -l
  ```