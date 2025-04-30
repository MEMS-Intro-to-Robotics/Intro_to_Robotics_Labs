# Lab 4: Creating a ROS2 Workspace and Writing Publisher and Subscriber Nodes

**Instructor:** Dr. Siobhan Oca, PhD  
**Staff Engineer:** Evan Kusa  
**Date:** September 19, 2024  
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
    - [Source the ROS2 Environment](#51-source-the-ros2-environment)  
    - [Create the Workspace](#52-create-the-workspace)  
    - [Create a ROS2 Package](#53-create-a-ros2-package)  
    - [Write Node A (Publisher)](#54-write-node-a-publisher)  
    - [Write Node B (Pub+Sub)](#55-write-node-b-pubsub)  
    - [Write Node C (Subscriber)](#56-write-node-c-subscriber)  
    - [Edit `package.xml`](#57-edit-packagexml)  
    - [Edit `setup.py`](#58-edit-setuppy)  
    - [Build the Package](#59-build-the-package)  
    - [Source and Run the Nodes](#510-source-and-run-the-nodes)  
6. [Results and Observations](#6-results-and-observations)  
7. [Analysis and Questions](#7-analysis-and-questions)  
8. [Conclusion](#8-conclusion)  
9. [References](#9-references)  
10. [Appendix: Troubleshooting](#10-appendix-troubleshooting)  

---

## Introduction

### Overview

This lab introduces you to ROS2 by walking you through the process of setting up a workspace and writing basic publisher and subscriber nodes in Python. You'll create a chain of three nodes that communicate via topics.

### Background

ROS2 provides enhanced modularity, real-time capabilities, and secure communication compared to ROS1. In ROS2, tools like `colcon` replace `catkin` for building workspaces.

---

## Objectives

### Primary Goal

Set up a ROS2 workspace, write basic publisher and subscriber nodes, and demonstrate inter-node communication.

### Learning Outcomes

- Understand ROS2 concepts: workspaces, nodes, topics, messages.
- Create and build a ROS2 Python package.
- Write and run ROS2 publisher and subscriber nodes.
- Debug node communication using ROS2 tools.

---

## Pre-Lab Preparation

### Readings

- [ROS2 Beginner Tutorials](https://docs.ros.org/en/iron/Tutorials.html)
- [ROS1 vs ROS2: Design Changes](https://design.ros2.org/articles/changes.html)
- [Writing a Python Publisher/Subscriber](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html)

### Questions

1. How does ROS2 improve modularity and real-time performance over ROS1?
2. What is the role of a ROS2 workspace?
3. How do publisher and subscriber nodes communicate?
4. What are common use cases for publisher/subscriber nodes?
5. How would you troubleshoot a node that isn’t publishing or receiving messages?

---

## Equipment and Software

### Hardware

- Computer or lab machine with Ubuntu 22.04 and VM configured from Lab 1

### Software

- ROS2 Iron Irwini
- Python 3.10+
- Colcon

---

## Lab Procedure

### 1. Source the ROS2 Environment

```bash
source /opt/ros/iron/setup.bash
```

### 2. Create the Workspace

```bash
mkdir -p ~/workspaces/ros2_ws_tutorial/src
cd ~/workspaces/ros2_ws_tutorial/
```

### 3. Create a ROS2 Package

```bash
cd src
ros2 pkg create --build-type ament_python --license Apache-2.0 my_first_package
```

---

### 4. Write Node A (Publisher)

Save this as `Pub_NodeA.py` inside `my_first_package/my_first_package/`:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class Pub_NodeA(Node):
    def __init__(self):
        super().__init__('node_a')
        self.publisher_ = self.create_publisher(String, 'communication_topic', 1)
        self.timer = self.create_timer(2, self.timer_callback)

    def timer_callback(self):
        msg = String()
        msg.data = 'Hello from Node A!'
        self.publisher_.publish(msg)
        self.get_logger().info(f'Node A: Sending: "{msg.data}"')

def main(args=None):
    rclpy.init(args=args)
    node = Pub_NodeA()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```

---

### 5. Write Node B (Pub+Sub)

Save this as `PubSub_NodeB.py`:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class PubSub_NodeB(Node):
    def __init__(self):
        super().__init__('node_b')
        self.subscription = self.create_subscription(
            String, 'communication_topic', self.listener_callback, 10)
        self.publisher_ = self.create_publisher(String, 'topic_to_node_c', 10)

    def listener_callback(self, msg):
        self.get_logger().info(f'Node B: Received: "{msg.data}"')
        new_msg = String()
        new_msg.data = 'Hello from Node B!'
        self.publisher_.publish(new_msg)
        self.get_logger().info(f'Node B: Sending: "{new_msg.data}"')

def main(args=None):
    rclpy.init(args=args)
    node = PubSub_NodeB()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```

---

### 6. Write Node C (Subscriber)

Save this as `Sub_NodeC.py`:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class Sub_NodeC(Node):
    def __init__(self):
        super().__init__('node_c')
        self.subscription = self.create_subscription(
            String, 'topic_to_node_c', self.listener_callback, 10)

    def listener_callback(self, msg):
        self.get_logger().info(f'Node C: Received: "{msg.data}"')

def main(args=None):
    rclpy.init(args=args)
    node = Sub_NodeC()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```

---

### 7. Edit `package.xml`

Add:

```xml
<exec_depend>rclpy</exec_depend>
<exec_depend>std_msgs</exec_depend>
```

---

### 8. Edit `setup.py`

Make sure your `entry_points` section looks like this:

```python
entry_points={
    'console_scripts': [
        'Publisher = my_first_package.Pub_NodeA:main',
        'PubSub = my_first_package.PubSub_NodeB:main',
        'Subscriber = my_first_package.Sub_NodeC:main',
    ],
},
```

---

### 9. Build the Package

```bash
cd ~/workspaces/ros2_ws_tutorial
rosdep install -i --from-path src --rosdistro iron -y
colcon build
```

---

### 10. Source and Run the Nodes

#### In Terminal 1:

```bash
source install/setup.bash
ros2 run my_first_package Publisher
```

#### In Terminal 2:

```bash
source install/setup.bash
ros2 run my_first_package PubSub
```

#### In Terminal 3:

```bash
source install/setup.bash
ros2 run my_first_package Subscriber
```

---

## Results and Observations

### Expected Results

- Node A publishes to `communication_topic`
- Node B receives, logs, and publishes to `topic_to_node_c`
- Node C receives and logs Node B's message

### Data Collection

- Record terminal outputs from all three nodes
- Observe timing and sequencing of messages

---

## Analysis and Questions

1. How is message delivery ensured in ROS2? Discuss the use of QoS.
2. How could you modify the nodes to accept dynamic input (e.g. sensor or user input)?

### Discussion Points

- How modularity and DDS-based communication benefit robotics
- When to use publisher/subscriber patterns over services or actions

---

## Conclusion

### Summary

You successfully:

- Set up a ROS2 workspace and package
- Created and connected multiple ROS2 nodes
- Practiced debugging and analyzing node communication

### Future Work

Try:

- Using parameters
- Adding sensor data inputs
- Exploring actions and services

---

## References

- [ROS2 Iron Tutorials](https://docs.ros.org/en/iron/Tutorials.html)
- [ROS1 vs ROS2](https://design.ros2.org/articles/changes.html)
- [Publisher/Subscriber Tutorial](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html)

---

## Appendix: Troubleshooting

### Common Issues

#### ROS2 not recognized

```bash
source /opt/ros/iron/setup.bash
```

#### Nodes not running

Ensure you source the workspace in each terminal:

```bash
source install/setup.bash
```

#### Topic mismatch

Check available topics:

```bash
ros2 topic list
```

#### Permissions

```bash
chmod +x your_script.py
```

#### View topic contents

```bash
ros2 topic echo <topic_name>
```

#### View node info

```bash
ros2 node info <node_name>
```