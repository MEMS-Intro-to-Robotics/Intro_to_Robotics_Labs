# Lab 9: Path Planning with A\* Search Algorithm in ROS2

**Professor:** Dr. Siobhan Oca, PhD  
**Staff Engineer:** Evan Kusa  
**Date:** November 14, 2024  
**Course:** *Introduction to Robotics and Automation | ECE 383/ME 555 Lab*  
**Department:** Thomas Lord Department of Mechanical Engineering and Materials Science  
**University:** Duke University  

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
- [ROS2 Navigation2 Documentation](https://navigation.ros.org/)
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

A good heuristic must be **admissible** (never overestimates) and ideally **consistent** (triangle inequality holds). You’ll likely use:

- **Manhattan Distance:** `|x1 - x2| + |y1 - y2|`
- **Euclidean Distance:** `sqrt((x1 - x2)² + (y1 - y2)²)`
- **Diagonal Distance:** `max(|x1 - x2|, |y1 - y2|)`

Review this [A\* pseudocode](#):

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

Use a ROS2 Python package from a previous lab or create a new one. Make sure it includes:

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
- Compute optimal path to a frontier using A\*
- Publish the path or sequentially send goals to the robot

#### 3.3 Notes for A\* Integration

- Represent map as a 2D numpy array
- Convert world coordinates to grid indices and back
- Use a priority queue (heapq or `queue.PriorityQueue`)
- Skip cells where occupancy > 0 (occupied)

---

### Step 4: Execute the Path

You may:

- Publish a `nav_msgs/Path` message, or
- Send sequential goals using `geometry_msgs/PoseStamped` to the Nav2 stack

Example strategy:

```python
# After computing optimal path as list of (x, y) cells
for pose in path:
    goal_pose = PoseStamped()
    goal_pose.header.frame_id = "map"
    goal_pose.pose.position.x = pose[0]
    goal_pose.pose.position.y = pose[1]
    ...
```

---

### Step 5: Testing and Verification

#### 5.1 Launch Simulation

```bash
r2humble
ros2 launch turtlebot4_ignition_bringup ignition.launch.py world:=maze
```

#### 5.2 Run SLAM + Navigation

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

- Try different start and goal positions
- Compare performance with different heuristics
- Optional:
  - Add node/path visualizations in RViz
  - Implement path smoothing
  - Add support for dynamic re-planning

---

## Results and Observations

### Expected Results

- TurtleBot computes and follows an A\*-planned path
- Obstacles are avoided based on occupancy data
- Algorithm computes paths in reasonable time with acceptable path quality

### Data to Collect

- Logs of nodes expanded, path length, computation time
- Screenshots or videos of robot navigating
- Plots of path overlayed on map (if applicable)

---

## Submission Requirements

- **Code**: Fully commented source code for your A\* planner
- **Screenshots**: Images showing the robot following paths
- **Write-Up**:
  - Description of implementation
  - Answers to analysis questions
  - Performance evaluation
- **Group Info**: Names and individual contributions
- **GitLab Repo**: Include the URL in your PDF

Submit these materials as part of Homework 11.

---

## Analysis and Questions

1. **A\* Implementation**
   - How did you implement A\* and integrate it into ROS2?
   - What data structures did you use for open/closed sets?
   - What heuristic did you choose and why?

2. **Performance**
   - How efficient was your planner in time and optimality?
   - Any performance bottlenecks or unexpected behaviors?

3. **Challenges**
   - How did you handle obstacles?
   - What was hard about integrating with the TurtleBot 4 or Nav2?

4. **Comparisons**
   - How does A\* compare to other planners (e.g., Dijkstra, RRT)?
   - When might A\* be a poor choice?

5. **Extensions**
   - How could you adapt A\* to handle dynamic obstacles?
   - Describe a real-world system where A\* would be appropriate.

---

## Discussion Points

A\* is optimal for static, grid-based environments with known maps, but real-world robotics presents challenges like map noise, sensor uncertainty, and moving obstacles.

**Discuss:**  
What are the real-world limitations of A\* in robotic applications? How do map resolution and sensor data quality affect it? How could alternative planners overcome these?

---

## Conclusion

### Summary

You implemented A\* search in a simulated robotics context using ROS2 and TurtleBot 4. You learned how to handle grid maps, use heuristics, and direct real-world behavior with a theoretical algorithm. This bridges algorithm design with practical robotic system control.

### Future Work

Next steps could include:
- Implementing Dijkstra, PRM, or RRT
- Dynamic re-planning for moving obstacles
- Integrating SLAM uncertainty into planning
- Using learning-based approaches for costmaps or goal selection

---

## References

- [A* Search - Wikipedia](https://en.wikipedia.org/wiki/A*_search_algorithm)
- [Red Blob Games - A* Visual Guide](https://www.redblobgames.com/pathfinding/a-star/introduction.html)
- [ROS2 Navigation2 Documentation](https://navigation.ros.org/)
- [TurtleBot 4 Documentation](https://turtlebot.github.io/turtlebot4-user-manual/)
- [ROS2 Humble Docs](https://docs.ros.org/en/humble/index.html)

---

## Appendix

### ROS2 and Git Command Reference

Refer to the [Intro to Robotics Reference Guide](https://gitlab.oit.duke.edu/introtorobotics/reference-guide/-/wikis/home) for help with:

- ROS2 workspace and node setup
- Launch file creation
- Common git workflows
- Debugging Gazebo, RViz, and bridge tools