# Lab 9: Path Planning with A\* Search Algorithm in ROS2

**Professor:** Dr. Siobhan Oca, PhD  
**Staff Engineer:** Evan Kusa  
**Date:** November 14, 2024  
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
   - [Step 1: Understand A\* Search](#step-1-understand-a-search)  
   - [Step 2: Set Up Your Workspace](#step-2-set-up-your-workspace)  
   - [Step 3: Implement the A\* Algorithm](#step-3-implement-the-a-algorithm)  
   - [Step 4: Execute the Path](#step-4-execute-the-path)  
   - [Step 5: Testing and Verification](#step-5-testing-and-verification)  
   - [Step 6: Experimentation and Enhancements](#step-6-experimentation-and-enhancements)  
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

In this lab, you will implement the A\* search algorithm for autonomous robotic path planning. Your goal is to enable the TurtleBot 4 to dynamically map an environment, identify frontiers, and plan optimal paths using A\* in a ROS2 Humble simulation environment.

### Background

Path planning enables robots to navigate efficiently through space. The A\* algorithm is a widely used search algorithm that combines the precision of Dijkstra’s Algorithm with the speed of Greedy Best-First Search by using heuristics.

---

## Objectives

### Primary Goal

Implement the A\* algorithm to enable TurtleBot 4 to autonomously explore and map a simulated environment by planning paths to frontiers.

### Learning Outcomes

- Understand the theory and mechanics behind A\*.
- Translate A\* pseudocode into Python within ROS2.
- Apply path planning to real-time robotic navigation.
- Analyze algorithmic performance in real-world-like simulation.

---

## Pre-Lab Preparation

### Readings

- [A* Search Algorithm - Wikipedia](https://en.wikipedia.org/wiki/A*_search_algorithm)
- [Introduction to A* - Red Blob Games](https://www.redblobgames.com/pathfinding/a-star/introduction.html)
- [ROS2 Navigation2 Documentation](https://docs.nav2.org/)
- [TurtleBot 4 Documentation](https://turtlebot.github.io/turtlebot4-user-manual/)

### Questions

1. **A\* Fundamentals:** How does A\* find the shortest path? Explain g(n), h(n), and f(n).
2. **Heuristic Design:** Why is the heuristic function important, and what properties must it have?
3. **ROS2 Integration:** How might you use ROS2 topics and data structures to integrate A\* with TurtleBot 4?

---

## Equipment and Software

### Hardware

- A computer running Ubuntu 22.04  
  - Either the class VM or a lab desktop

### Software

- ROS2 Humble  
- TurtleBot 4 packages  
- Python 3  
- NumPy  

---

## Lab Procedure

### Step 1: Understand A\* Search

**Key Concepts:**

- `g(n)` = cost from start to node `n`  
- `h(n)` = heuristic cost from node `n` to goal  
- `f(n)` = `g(n) + h(n)`

A good heuristic must be:

- **Admissible**: Never overestimates the true cost  
- **Consistent**: Obeys the triangle inequality

Common heuristics:

- **Manhattan Distance:** `|x1 - x2| + |y1 - y2|`
- **Euclidean Distance:** `sqrt((x1 - x2)² + (y1 - y2)²)`
- **Diagonal Distance:** `max(|x1 - x2|, |y1 - y2|)`

#### A\* Pseudocode

```text
function AStar(start, goal)
    openSet := priority queue containing start
    cameFrom := empty map
    gScore[start] := 0
    fScore[start] := heuristic(start, goal)

    while openSet is not empty
        current := node in openSet with lowest fScore
        if current == goal
            return reconstruct_path(cameFrom, current)

        for each neighbor of current
            tentative_gScore := gScore[current] + distance(current, neighbor)
            if tentative_gScore < gScore[neighbor]
                cameFrom[neighbor] := current
                gScore[neighbor] := tentative_gScore
                fScore[neighbor] := gScore[neighbor] + heuristic(neighbor, goal)
```

---

### Step 2: Set Up Your Workspace

Create your ROS2 Python package:

```bash
ros2 pkg create --build-type ament_python turtlebot4_astar --dependencies rclpy nav_msgs geometry_msgs
```

---

### Step 3: Implement the A\* Algorithm

#### 3.1 Subscribing to the Map

```python
from nav_msgs.msg import OccupancyGrid

def map_callback(self, msg):
    self.map_data = msg
    self.resolution = msg.info.resolution
    self.origin_x = msg.info.origin.position.x
    self.origin_y = msg.info.origin.position.y
    self.width = msg.info.width
    self.height = msg.info.height
    self.map_received = True
```

#### 3.2 Node Responsibilities

- Subscribe to `/map`  
- Identify frontiers  
- Compute optimal path using A\*  
- Publish path or send goals to Nav2

#### 3.3 Implementation Tips

- Use a 2D NumPy array to store occupancy grid  
- Use a priority queue (`heapq` or `queue.PriorityQueue`)  
- Convert between world coordinates and grid indices  
- Skip cells with `occupancy > 0`

---

### Step 4: Execute the Path

Option 1: Publish a `nav_msgs/Path`  
Option 2: Send `PoseStamped` goals to Nav2:

```python
for pose in path:
    goal_pose = PoseStamped()
    goal_pose.header.frame_id = "map"
    goal_pose.pose.position.x = pose[0]
    goal_pose.pose.position.y = pose[1]
    # Send to Nav2
```

---

### Step 5: Testing and Verification

#### 5.1 Launch Simulation

```bash
r2humble
ros2 launch turtlebot4_ignition_bringup ignition.launch.py world:=maze
```

#### 5.2 SLAM + Navigation

```bash
r2humble
ros2 launch turtlebot4_ignition_bringup turtlebot4_spawn.launch.py slam:=true nav2:=true rviz:=true
```

#### 5.3 Bridge Gazebo Topics

```bash
r2humble
ros2 run ros_gz_bridge parameter_bridge \
  /world/maze/model/turtlebot4/link/rplidar_link/sensor/rplidar/scan@sensor_msgs/msg/LaserScan@ignition.msgs.LaserScan \
  --ros-args -r /world/maze/model/turtlebot4/link/rplidar_link/sensor/rplidar/scan:=/scan
```

#### 5.4 Run Your Node

```bash
r2humble
source ~/workspaces/turtlebot4_ws/install/setup.bash
ros2 run turtlebot4_astar astar_planner_node
```

---

### Step 6: Experimentation and Enhancements

- Vary start and goal positions  
- Compare heuristic types  
- Add:
  - RViz path visualization  
  - Path smoothing  
  - Dynamic re-planning  

---

## Results and Observations

### Expected Results

- TurtleBot follows a planned path using A\*  
- Avoids obstacles  
- Reasonable computation time and efficient paths  

### Data to Collect

- Path length, time taken, nodes expanded  
- Screenshots or videos  
- Optional: Plot paths on map  

---

## Submission Requirements

Submit the following as part of Homework 11:

- **Code**: Well-documented A\* planner Python script  
- **Media**: Screenshots or videos of execution  
- **Report**:  
  - Implementation explanation  
  - Answers to analysis questions  
  - Performance summary  
- **Group Details**: Name and contributions  
- **Repository Link**: URL to your GitLab repo  

---

## Analysis and Questions

1. **A\* Implementation**  
   - How did you implement and integrate A\* into ROS2?  
   - What data structures did you use?  

2. **Performance**  
   - Was your planner efficient?  
   - Any lag or bottlenecks?  

3. **Challenges**  
   - How did you handle occupancy and integration with Nav2?  

4. **Comparisons**  
   - When is A\* better or worse than Dijkstra or RRT?  

5. **Extensions**  
   - How would you handle dynamic environments?  
   - Give an example where A\* is useful in the real world.

---

## Discussion Points

A\* is ideal for static, known maps. But real robots face:

- Sensor noise  
- Incomplete or dynamic maps  
- Computational limits  

**Discuss:**  
How do real-world conditions challenge A\*? What are strategies to adapt it? When should another planner be used?

---

## Conclusion

### Summary

You implemented A\* in a robotics context, interfacing ROS2, occupancy maps, and navigation goals. You connected theory with simulation to solve real path planning problems.

### Future Work

Next steps may include:

- Implementing Dijkstra, PRM, or RRT  
- Dynamic obstacle avoidance  
- SLAM-aware path planning  
- Learning-based decision making  

---

## References

- [A\* Search - Wikipedia](https://en.wikipedia.org/wiki/A*_search_algorithm)  
- [Red Blob Games - A\*](https://www.redblobgames.com/pathfinding/a-star/introduction.html)  
- [ROS2 Navigation2 Documentation](https://docs.nav2.org/)  
- [TurtleBot 4 Manual](https://turtlebot.github.io/turtlebot4-user-manual/)  
- [ROS2 Humble Docs](https://docs.ros.org/en/humble/index.html)

---

## Appendix

### ROS2 and Git Command Reference

Refer to the [Intro to Robotics Reference Guide](https://gitlab.oit.duke.edu/introtorobotics/reference-guide/-/wikis/home) for help with:

- ROS2 workspaces and packages  
- Git workflows  
- Debugging simulation  
- Common launch tools and bridges  