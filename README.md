# Differential Drive Autonomous Mobile Robot (AMR)
## Complete Technical Project Documentation

**Project Repository:**  
https://github.com/svenkat934-byte/differential_drive_amr_workspace

**Project Category:** Robotics / Autonomous Mobile Robotics  
**Robot Type:** Differential Drive Autonomous Mobile Robot  
**Middleware:** ROS 2 Jazzy  
**Simulation:** Gazebo Harmonic  
**Visualization:** RViz2  
**Robot Description:** URDF / Xacro  
**Control Framework:** ROS 2 Control  
**Navigation Framework:** Nav2  
**Programming Languages:** C++, Python, XML, YAML, JavaScript, HTML and CSS

---

# PART I – PROJECT FOUNDATION

# 1. Project Overview

The Differential Drive Autonomous Mobile Robot (AMR) project is developed using ROS 2 with a modular, package-oriented software architecture.

The objective is to develop a simulated autonomous mobile robot capable of:

- Operating in a simulated environment.
- Interacting with the environment through simulated sensors.
- Generating environmental maps using SLAM.
- Estimating its position using AMCL.
- Planning collision-aware paths using search algorithms.
- Executing robot motion using motion-control algorithms.
- Navigating autonomously using the Nav2 framework.
- Supporting browser-based manual teleoperation.

The software architecture is divided into independent ROS 2 packages. Each package is responsible for a specific functionality, making the system modular, scalable and maintainable.

The project uses a ROS 2 overlay workspace:

```text
differential_drive_amr_workspace/
```

The workspace contains the robot description, controller, mapping, localization, planning, motion and navigation components.

## 1.1 Project Objectives

1. Develop a differential-drive robot model using URDF and Xacro.
2. Integrate CAD-designed mechanical components through STL meshes.
3. Configure robot physical properties, collision geometry and inertial properties.
4. Simulate the robot using Gazebo.
5. Visualize the robot and its coordinate frames using RViz2.
6. Implement differential-drive motion control using ROS 2 Control.
7. Develop browser-based robot teleoperation.
8. Generate environmental maps using SLAM Toolbox.
9. Estimate robot position using Adaptive Monte Carlo Localization (AMCL).
10. Implement A* and Dijkstra path-planning algorithms.
11. Develop motion-control algorithms such as Pure Pursuit and PD-based motion control.
12. Integrate autonomous navigation using Nav2.
13. Coordinate system components through centralized ROS 2 launch files.

---

# 2. ROS 2 Workspace Architecture

## 2.1 Workspace Creation

The workspace was created using the standard ROS 2 workspace structure.

```bash
mkdir -p differential_drive_amr_workspace/src
cd differential_drive_amr_workspace/src
```

## 2.2 ROS 2 Package Structure

The project contains the following packages:

```text
differential_drive_amr_workspace/
│
└── src/
    │
    ├── diff_amr_bringup/
    ├── diff_amr_controller/
    ├── diff_amr_description/
    ├── diff_amr_localization/
    ├── diff_amr_mapping/
    ├── diff_amr_motion/
    ├── diff_amr_msgs/
    ├── diff_amr_navigation/
    ├── diff_amr_planning/
    ├── diff_amr_utils/
    │
    ├── diff_amr_py_examples/
    └── diff_amr_scripts/
```

### Build Systems

**ament_cmake:**

Used for the CMake-based ROS 2 packages.

**ament_python:**

Used for the Python-based ROS 2 packages.

## 2.3 Package Responsibilities

| Package | Responsibility |
|---|---|
| diff_amr_bringup | Centralized system integration |
| diff_amr_controller | Robot motion controller |
| diff_amr_description | Robot model and simulation |
| diff_amr_localization | Robot position estimation |
| diff_amr_mapping | Environmental mapping |
| diff_amr_motion | Motion-control algorithms |
| diff_amr_msgs | Custom ROS 2 messages |
| diff_amr_navigation | Autonomous navigation |
| diff_amr_planning | Path-planning algorithms |
| diff_amr_utils | Common utilities |
| diff_amr_py_examples | Python ROS 2 examples |
| diff_amr_scripts | Python utility scripts |

## 2.4 Overall System Architecture

```mermaid
flowchart TB

    A["Differential Drive AMR"]

    A --> B["Robot Description"]
    A --> C["Robot Controller"]
    A --> D["Mapping"]
    A --> E["Localization"]
    A --> F["Path Planning"]
    A --> G["Motion Planning"]
    A --> H["Navigation"]
    A --> I["Web Teleoperation"]

    B --> J["URDF / Xacro"]
    B --> K["Gazebo / RViz2"]

    C --> L["ROS 2 Control"]
    C --> M["Twist Mux"]

    D --> N["SLAM Toolbox"]
    N --> O["Occupancy Grid Map"]

    E --> P["AMCL"]
    P --> Q["Robot Pose"]

    F --> R["A* / Dijkstra"]
    R --> S["Planned Path"]

    G --> T["PD / Pure Pursuit"]

    H --> U["Nav2"]
    U --> V["Behavior Trees"]

    I --> W["ROSbridge"]
```

---

# PART II – ROBOT DESCRIPTION AND CONTROL

# 3. Robot Description Package

## Package: `diff_amr_description`

The robot description package contains the robot's mechanical model, simulation resources, sensor configurations and visualization files.

It uses URDF and Xacro to describe the robot's physical and kinematic structure.

### 3.1 Package Directory Structure

```text
diff_amr_description/
│
├── launch/
│   ├── display.launch.py
│   └── gazebo.launch.py
│
├── meshes/
├── models/
├── photos/
├── rviz/
│   └── display.rviz
├── urdf/
├── worlds/
│   ├── small_house
│   └── small_warehouse
│
├── CMakeLists.txt
└── package.xml
```

### 3.2 CAD Integration

The robot's mechanical components are designed using CAD software and exported into STL format.

These components are integrated into the URDF/Xacro model.

Major components:

- Base link.
- Left wheel.
- Right wheel.
- Caster.
- Top lid.
- LiDAR.
- IMU.
- Camera.
- Dock.

### 3.3 URDF/Xacro Description

The robot description defines:

- Links and joints.
- Visual geometry.
- Collision geometry.
- Mass and inertia.
- Sensor mounting positions.
- Wheel joints.
- Simulation plugins.
- ROS 2 Control interfaces.

### 3.4 RViz2 Visualization

Launch:

```bash
ros2 launch diff_amr_description display.launch.py
```

The launch file starts:

- Robot State Publisher.
- Joint State Publisher GUI.
- RViz2.

The robot description is processed and passed to the robot state publisher, which calculates the transformations between robot links.

The joint-state GUI allows manual joint movement for testing.

### 3.5 Gazebo Simulation

Launch:

```bash
ros2 launch diff_amr_description gazebo.launch.py
```

The launch file starts Gazebo, loads the selected world and spawns the robot.

The Gazebo-ROS bridge provides communication for simulated sensor data, including:

- Clock.
- LiDAR.
- IMU.
- Camera.

---

# 4. Robot Controller Package

## Package: `diff_amr_controller`

This package manages the robot's motion-control infrastructure.

It integrates ROS 2 Control, differential-drive control, joint-state broadcasting, velocity command multiplexing and web teleoperation.

### 4.1 Package Structure

```text
diff_amr_controller/
│
├── config/
│   ├── diff_amr_controllers.yaml
│   ├── twist_mux_locks.yaml
│   └── twist_mux_topics.yaml
│
├── launch/
│   ├── controller.launch.py
│   └── web_control.launch.py
│
├── CMakeLists.txt
└── package.xml
```

### 4.2 Differential Drive Controller

Configuration:

`diff_amr_controllers.yaml`

Controller type:

```yaml
diff_drive_controller:
  type: diff_drive_controller/DiffDriveController
```

The controller converts the required linear and angular velocity into left and right wheel velocities.

Differential-drive equations:

\[
v = \frac{v_R+v_L}{2}
\]

\[
\omega = \frac{v_R-v_L}{b}
\]

Where:

- \(v\): Linear velocity.
- \(\omega\): Angular velocity.
- \(v_R\): Right wheel velocity.
- \(v_L\): Left wheel velocity.
- \(b\): Wheel separation.

### 4.3 Joint State Broadcaster

The joint-state broadcaster publishes the joint position and velocity information.

It makes the robot's joint states available to other ROS 2 components.

### 4.4 Twist Mux

Twist Mux provides centralized velocity command selection.

It receives commands from different sources and selects the appropriate command based on configured priorities and lock conditions.

Configuration files:

- `twist_mux_topics.yaml`
- `twist_mux_locks.yaml`

### 4.5 Web Teleoperation

The web interface contains:

```text
web/
├── app.js
├── index.html
└── style.css
```

The browser communicates with ROS 2 using ROSbridge WebSocket.

A Python HTTP server hosts the web interface on port 8000.

### 4.6 Controller Launch

```bash
ros2 launch diff_amr_controller controller.launch.py
```

Starts the controller manager and the controller spawners.

Web-control launch:

```bash
ros2 launch diff_amr_controller web_control.launch.py
```

Starts the configured ROSbridge, HTTP server and Twist Mux components.

---

# PART III – ENVIRONMENTAL MAPPING

# 5. Mapping Package

## Package: `diff_amr_mapping`

The mapping package is responsible for generating a representation of the robot's surrounding environment.

It uses SLAM Toolbox to perform Simultaneous Localization and Mapping (SLAM).

SLAM allows the robot to estimate its position while constructing a map of an unknown environment.

The robot uses its simulated sensor measurements, particularly LiDAR data, to observe the surrounding environment.

The generated map is represented using an occupancy grid.

## 5.1 Package Directory Structure

```text
diff_amr_mapping/
│
├── config/
│   └── slam_toolbox.yaml
│
├── maps/
│
├── launch/
│   └── slam.launch.py
│
├── rviz/
│
├── CMakeLists.txt
└── package.xml
```

### 5.2 SLAM Toolbox Configuration

Configuration file:

```text
config/slam_toolbox.yaml
```

This file contains the parameters required by SLAM Toolbox.

SLAM Toolbox uses laser scan measurements and robot transformations to estimate the robot's movement and construct an environmental map.

The main SLAM processing workflow includes:

1. Receiving LiDAR scan measurements.
2. Obtaining the robot's transformation information.
3. Estimating the robot's movement.
4. Associating new scans with previously observed areas.
5. Updating the map.
6. Publishing the occupancy grid.

### 5.3 Occupancy Grid Map

The generated map is represented by `nav_msgs/msg/OccupancyGrid`.

An occupancy grid divides the environment into equally sized cells.

Each cell represents an estimated occupancy value.

Typical interpretations:

| Occupancy Value | Meaning |
|---|---|
| -1 | Unknown |
| 0 | Free |
| 1–100 | Occupancy probability representation |

The map contains:

- Width.
- Height.
- Resolution.
- Origin.
- Occupancy data.

The map resolution determines the physical size represented by each grid cell.

For example, a resolution of 0.05 means each cell represents 5 cm × 5 cm.

## 5.4 SLAM Launch File

Launch file:

```text
launch/slam.launch.py
```

The launch file integrates the following components:

1. SLAM Toolbox.
2. Nav2 Map Saver Server.
3. Nav2 Lifecycle Manager.

### SLAM Toolbox Node

Loads the parameters from:

```text
slam_toolbox.yaml
```

It processes laser scan data and builds the environment map.

### Map Saver Server

The map saver server is configured with:

- Save map timeout: 5.0 seconds.
- Use simulation time: `use_sim_time`.

It provides lifecycle-based map-saving functionality.

### Lifecycle Manager

The lifecycle manager manages the lifecycle state of the map saver node.

Lifecycle management allows managed nodes to transition through states such as:

- Unconfigured.
- Inactive.
- Active.
- Finalized.

This helps control the initialization and activation of the map-saving component.

## 5.5 Mapping Execution Procedure

### Terminal 1: Launch the Robot Simulation

```bash
ros2 launch diff_amr_bringup simulated_robot.launch.py
```

This starts the simulated robot and its associated components.

### Terminal 2: Launch SLAM

```bash
ros2 launch diff_amr_mapping slam.launch.py
```

SLAM Toolbox starts processing the sensor data.

### Mapping Operation

1. Open RViz2.
2. Add the map display.
3. Observe the map being generated.
4. Operate the robot through the available teleoperation interface.
5. Explore different parts of the environment.
6. Allow SLAM Toolbox to update the map as new areas are observed.

The robot must explore the environment sufficiently to generate a useful map.

## 5.6 Saving the Generated Map

After completing environmental exploration, save the map using:

```bash
ros2 run nav2_map_server map_saver_cli \
-f diff_amr_mapping/maps/small_house
```

Alternatively:

```bash
ros2 run nav2_map_server map_saver_cli -f "map_name"
```

The map saver CLI generates the map files.

Typically, the output includes:

```text
small_house.pgm
small_house.yaml
```

**PGM file:** Stores the occupancy grid image.

**YAML file:** Stores map metadata, including resolution, origin and image filename.

### 5.7 SLAM Architecture

```mermaid
flowchart TD

    A["Simulated Robot"]
    B["LiDAR Sensor"]
    C["/scan"]
    D["SLAM Toolbox"]
    E["Robot Transformations"]
    F["Occupancy Grid"]
    G["RViz2 Map Display"]
    H["Map Saver"]
    I["PGM Map"]
    J["YAML Metadata"]

    A --> B
    B --> C
    C --> D
    E --> D
    D --> F
    F --> G
    F --> H
    H --> I
    H --> J
```

### 5.8 Mapping Activity Diagram

```mermaid
flowchart TD

    A([Start])
    B["Launch Simulated Robot"]
    C["Launch SLAM Toolbox"]
    D["Receive LiDAR Data"]
    E["Estimate Robot Movement"]
    F["Update Occupancy Grid"]
    G{"Environment Exploration Complete?"}
    H["Continue Exploring"]
    I["Save Map"]
    J["Generate PGM and YAML"]
    K([End])

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G -- No --> H
    H --> D
    G -- Yes --> I
    I --> J
    J --> K
```

---

# PART IV – ROBOT LOCALIZATION

# 6. Localization Package

## Package: `diff_amr_localization`

After generating the environmental map, the next requirement is to estimate the robot's position within that map.

Localization determines the robot's position and orientation relative to a known environment.

The project uses Adaptive Monte Carlo Localization (AMCL) from the Nav2 framework.

AMCL estimates the robot's pose by comparing sensor measurements against the previously generated map.

## 6.1 Package Directory Structure

```text
diff_amr_localization/
│
├── config/
│   └── amcl.yaml
│
├── launch/
│   └── global_localization.launch.py
│
├── CMakeLists.txt
└── package.xml
```

## 6.2 AMCL Configuration

Configuration file:

```text
config/amcl.yaml
```

This file contains the parameters required by the AMCL node.

The configuration includes parameters related to:

- Particle filter.
- Laser scan model.
- Motion model.
- Update thresholds.
- Transform frames.
- Transform tolerance.
- Initial pose handling.

### AMCL Working Principle

AMCL uses a particle-filter-based localization technique.

A particle represents a possible robot pose.

Each particle has:

- Position X.
- Position Y.
- Orientation.
- Associated probability weight.

The localization algorithm updates the particle distribution based on robot movement and sensor observations.

The general workflow is:

1. Initialize a set of possible robot poses.
2. Predict particle movement using odometry.
3. Compare predicted laser observations with the known map.
4. Update particle weights.
5. Resample particles.
6. Estimate the most likely robot pose.

This process continues as the robot moves.

## 6.3 TF Architecture

Correct TF configuration is essential for localization.

The expected transformation structure is:

```mermaid
flowchart TD

    A["map"]
    B["odom"]
    C["base_footprint"]
    D["base_link"]
    E["lidar_link"]
    F["imu_link"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
```

### TF Frame Responsibilities

| Frame | Responsibility |
|---|---|
| map | Global reference frame |
| odom | Continuous local odometry frame |
| base_footprint | Robot ground-level reference |
| base_link | Robot body reference |
| lidar_link | LiDAR sensor reference |
| imu_link | IMU sensor reference |

**Important TF relationships:**

- `map → odom`: Published by AMCL.
- `odom → base_footprint`: Provided by the odometry source.
- `base_footprint → base_link`: Robot description.
- Sensor transformations: Defined through the robot description.

AMCL uses the odometry and sensor measurements to estimate the robot's position in the global map.

## 6.4 Global Localization Launch File

Launch file:

```text
launch/global_localization.launch.py
```

This launch file integrates the map server, AMCL and lifecycle manager.

### Components

**1. AMCL Configuration Argument**

Loads the AMCL YAML configuration.

**2. Map YAML Argument**

Provides the previously generated map file.

**3. Nav2 Map Server**

Loads the saved occupancy grid and publishes the map.

**4. Nav2 AMCL**

Estimates the robot's global pose using laser scan measurements, odometry and the known map.

**5. Lifecycle Manager**

Manages the lifecycle of:

- Map Server.
- AMCL.

It ensures that the required localization nodes are configured and activated.

## 6.5 Localization Workflow

```mermaid
flowchart TD

    A["Saved Map"]
    B["Map Server"]
    C["AMCL"]
    D["LiDAR Scan"]
    E["Odometry"]
    F["Particle Filter"]
    G["Estimated Robot Pose"]
    H["map → odom TF"]
    I["RViz2"]

    A --> B
    B --> C
    D --> C
    E --> C
    C --> F
    F --> G
    G --> H
    H --> I
```

## 6.6 Integration into Bringup

After validating localization independently, its launch description is integrated into the main bringup launch file.

The updated bringup architecture starts:

- Robot simulation.
- Robot visualization.
- Robot controller.
- Web teleoperation.
- Localization.

### Final Execution Command

```bash
ros2 launch diff_amr_bringup simulated_robot.launch.py
```

The localization system now starts as part of the centralized simulation launch.

The saved map is loaded, and AMCL estimates the robot's position within the environment.

The localization result can be observed in RViz2.

---

# PART V – PATH PLANNING

# 7. Planning Package

## Package: `diff_amr_planning`

The planning package contains the algorithms responsible for finding a feasible path between the robot's current position and a target position.

The project includes implementations of:

- A* Search Algorithm.
- Dijkstra's Algorithm.

These algorithms operate on an occupancy grid representation of the environment.

The purpose of this package is to understand and implement fundamental path-planning algorithms before integrating them into a complete autonomous navigation system.

## 7.1 A* Path Planning

A* is a heuristic-based graph-search algorithm used to find a path from a starting position to a target position.

It combines:

- Actual movement cost.
- Estimated remaining distance to the goal.

Its evaluation function is:

\[
f(n)=g(n)+h(n)
\]

Where:

- \(f(n)\): Total estimated cost.
- \(g(n)\): Actual cost from the start to the current node.
- \(h(n)\): Estimated cost from the current node to the goal.

### Manhattan Distance

The implementation uses Manhattan distance as its heuristic.

\[
h(n)=|x_n-x_g|+|y_n-y_g|
\]

Where:

- \(x_n,y_n\): Current grid position.
- \(x_g,y_g\): Goal grid position.

Manhattan distance is suitable for the four-directional movement model used in this implementation.

### Movement Directions

The algorithm considers four possible movement directions:

```python
explore_directions = [
    (-1, 0),
    (1, 0),
    (0, -1),
    (0, 1)
]
```

These represent:

- Left.
- Right.
- Down.
- Up.

Diagonal movement is not included.

## 7.2 A* Algorithm Data Structures

The implementation uses three important data structures.

| Data Structure | Purpose |
|---|---|
| PriorityQueue() | Selects the node with the lowest estimated total cost |
| set() | Tracks visited nodes |
| GraphNode | Stores grid position, costs and previous node |

### GraphNode Class

The `GraphNode` class represents an individual cell in the planning grid.

Its attributes are:

```python
class GraphNode:
    def __init__(self, x, y, cost=0, heuristic=0, prev=None):
        self.x = x
        self.y = y
        self.cost = cost
        self.heuristic = heuristic
        self.prev = prev
```

| Attribute | Description |
|---|---|
| x | Grid X coordinate |
| y | Grid Y coordinate |
| cost | Actual accumulated movement cost |
| heuristic | Estimated distance to the goal |
| prev | Previous node used for path reconstruction |

### GraphNode Methods

**`__lt__()`**

Compares two nodes using their total estimated cost.

\[
f(n)=cost+heuristic
\]

**`__eq__()`**

Checks whether two nodes represent the same grid coordinates.

**`__hash__()`**

Allows GraphNode objects to be stored in a set.

**`__add__()`**

Creates a neighbouring node by applying a movement direction.

## 7.3 AStarPlanner ROS 2 Node

The main planning implementation is contained in the `AStarPlanner` class.

```python
class AStarPlanner(Node):
```

The node is initialized with:

```python
super().__init__("a_star_node")
```

### ROS 2 Subscribers

**Map Subscriber**

```python
self.map_sub = self.create_subscription(
    OccupancyGrid,
    "/costmap",
    self.map_callback,
    map_qos
)
```

Receives the occupancy grid used for path planning.

The QoS configuration uses transient-local durability so the planner can receive retained map data from a compatible publisher.

**Goal Subscriber**

```python
self.pose_sub = self.create_subscription(
    PoseStamped,
    "/goal_pose",
    self.goal_callback,
    10
)
```

Receives the target position selected through RViz2.

### ROS 2 Publishers

**Path Publisher**

```python
self.path_pub = self.create_publisher(
    Path,
    "/a_star/path",
    10
)
```

Publishes the calculated path.

**Visited Map Publisher**

```python
self.map_pub = self.create_publisher(
    OccupancyGrid,
    "/a_star/visited_map",
    10
)
```

Publishes the explored search cells for visualization.

## 7.4 Map Callback

```python
def map_callback(self, map_msg: OccupancyGrid):
    self.map_ = map_msg
    self.visited_map_.header.frame_id = map_msg.header.frame_id
    self.visited_map_.info = map_msg.info
    self.visited_map_.data = [
        -1
    ] * (
        map_msg.info.height *
        map_msg.info.width
    )
```

This callback receives the occupancy grid.

It stores the map and initializes a separate grid for displaying visited cells.

## 7.5 Goal Callback

The goal callback is triggered whenever a new target pose is received.

The callback:

1. Checks whether a map is available.
2. Resets the visited map.
3. Requests the transformation from `map` to `base_footprint`.
4. Converts the robot's current position into a Pose.
5. Calls the planning function.
6. Publishes the calculated path.

The TF transformation is necessary because the planner needs the robot's current position in the same coordinate frame as the map.

## 7.6 World-to-Grid Conversion

The planner converts real-world coordinates into occupancy-grid coordinates.

\[
x_{grid}=
\frac{x_{world}-x_{origin}}{resolution}
\]

\[
y_{grid}=
\frac{y_{world}-y_{origin}}{resolution}
\]

The implementation is:

```python
def world_to_grid(self, pose: Pose) -> GraphNode:

    grid_x = int(
        (pose.position.x -
         self.map_.info.origin.position.x)
        / self.map_.info.resolution
    )

    grid_y = int(
        (pose.position.y -
         self.map_.info.origin.position.y)
        / self.map_.info.resolution
    )

    return GraphNode(grid_x, grid_y)
```

This allows the planner to operate on grid coordinates rather than continuous world coordinates.

## 7.7 Grid-to-World Conversion

After calculating the path, the planner converts grid coordinates back into world coordinates.

\[
x_{world}=x_{grid}\times resolution+x_{origin}
\]

\[
y_{world}=y_{grid}\times resolution+y_{origin}
\]

This conversion allows the generated path to be published as ROS 2 PoseStamped messages.

## 7.8 Occupancy Grid Cell Indexing

The occupancy grid stores its data in a one-dimensional array.

The two-dimensional grid coordinates are converted into a one-dimensional index using:

\[
index=y\times width+x
\]

Implementation:

```python
def pose_to_cell(self, node: GraphNode):
    return node.y * self.map_.info.width + node.x
```

This allows the algorithm to access the occupancy information of each grid cell.

## 7.9 A* Search Process

The planning function:

```python
def plan(self, start: Pose, goal: Pose):
```

performs the following operations:

1. Defines possible movement directions.
2. Initializes a priority queue.
3. Initializes the visited-node set.
4. Converts start and goal positions into grid coordinates.
5. Calculates the initial Manhattan distance.
6. Inserts the starting node into the priority queue.
7. Extracts the node with the lowest estimated cost.
8. Checks neighbouring cells.
9. Rejects visited, invalid and occupied cells.
10. Calculates movement cost and heuristic.
11. Inserts eligible neighbouring nodes.
12. Publishes visited cells.
13. Reconstructs the path using previous-node references.
14. Publishes the resulting path.

### A* Algorithm Flowchart

```mermaid
flowchart TD

    A([Start])
    B["Receive Occupancy Grid"]
    C["Receive Goal Pose"]
    D["Get Robot Pose using TF"]
    E["Convert Start and Goal to Grid"]
    F["Initialize Priority Queue"]
    G["Initialize Visited Set"]
    H["Extract Lowest Cost Node"]
    I{"Goal Reached?"}
    J["Generate Neighbouring Nodes"]
    K{"Neighbour Valid and Traversable?"}
    L["Calculate g(n) and h(n)"]
    M["Insert Node into Priority Queue"]
    N["Update Visited Map"]
    O{"Queue Empty?"}
    P["Reconstruct Path"]
    Q["Publish Path"]
    R["No Path Found"]
    S([End])

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I

    I -- Yes --> P
    I -- No --> J
    J --> K

    K -- Yes --> L
    L --> M
    K -- No --> O

    M --> N
    N --> O

    O -- No --> H
    O -- Yes --> R

    P --> Q
    Q --> S
    R --> S
```

## 7.10 A* Class Diagram

```mermaid
classDiagram

    class GraphNode {
        +int x
        +int y
        +float cost
        +float heuristic
        +GraphNode prev
        +__lt__(other)
        +__eq__(other)
        +__hash__()
        +__add__(other)
    }

    class AStarPlanner {
        +Buffer tf_buffer
        +TransformListener tf_listener
        +map_ map
        +visited_map_ OccupancyGrid
        +map_callback(map_msg)
        +goal_callback(pose)
        +plan(start, goal)
        +manhattan_distance(node, goal_node)
        +pose_on_map(node)
        +world_to_grid(pose)
        +grid_to_world(node)
        +pose_to_cell(node)
    }

    class OccupancyGrid {
        +MapMetaData info
        +int[] data
    }

    class PriorityQueue {
        +put(node)
        +get()
        +empty()
    }

    AStarPlanner --> GraphNode : creates and explores
    AStarPlanner --> OccupancyGrid : subscribes and publishes
    AStarPlanner --> PriorityQueue : manages search
    GraphNode --> GraphNode : previous node
```

## 7.11 A* ROS 2 Communication Sequence

```mermaid
sequenceDiagram

    participant R as RViz2
    participant A as AStarPlanner
    participant T as TF Buffer
    participant M as Occupancy Grid
    participant Q as Priority Queue

    M->>A: Publish /costmap
    R->>A: Publish /goal_pose
    A->>T: Lookup map to base_footprint
    T-->>A: Current Robot Transform

    A->>A: Convert world coordinates to grid
    A->>Q: Insert start node

    loop Until goal found or queue empty
        A->>Q: Extract lowest cost node
        Q-->>A: Current node
        A->>A: Explore neighbouring cells
        A->>A: Calculate movement and heuristic costs
        A->>Q: Insert eligible nodes
        A->>M: Publish visited map
    end

    A->>A: Reconstruct path
    A-->>R: Publish /a_star/path
```

## 7.12 Dijkstra Algorithm

Dijkstra's algorithm is another graph-search algorithm used for finding the minimum-cost path between a starting node and a destination.

Unlike A*, Dijkstra does not use a heuristic.

Its evaluation function is:

\[
f(n)=g(n)
\]

Where \(g(n)\) represents the accumulated movement cost.

Dijkstra explores nodes according to their actual accumulated cost.

### A* vs Dijkstra

| Feature | A* | Dijkstra |
|---|---|---|
| Search Strategy | Heuristic-based | Cost-based |
| Heuristic | Yes | No |
| Evaluation | \(g(n)+h(n)\) | \(g(n)\) |
| Goal Direction | Uses estimated goal distance | No goal-directed heuristic |
| Search Efficiency | Often explores fewer nodes | May explore more nodes |
| Optimality | Depends on heuristic and implementation | Optimal with non-negative edge costs and correct implementation |

In the project testing, A* demonstrated faster path planning than the Dijkstra implementation.

This is expected when a suitable heuristic guides the search toward the goal.

Actual performance depends on the map, cost model, implementation and search space.

## 7.13 Testing the Planning Algorithm

### Terminal 1

Launch the complete simulated robot:

```bash
ros2 launch diff_amr_bringup simulated_robot.launch.py
```

### Terminal 2

Run the A* planner:

```bash
ros2 run diff_amr_planning a_star_planner.py
```

### RViz2 Configuration

Add the following displays:

- Map.
- Robot Model.
- TF.
- Path.
- OccupancyGrid for the visited map, if desired.

Configure the path display to subscribe to:

```text
/a_star/path
```

Configure the visited-map display to subscribe to:

```text
/a_star/visited_map
```

Select the RViz2 goal tool and click a target position on the map.

The planner receives the goal pose, calculates a path and publishes the resulting path.

The generated path can then be visualized in RViz2.

---

# PART VI – MOTION PLANNING AND CONTROL

# 8. Motion Package

## Package: `diff_amr_motion`

After implementing and testing path-planning algorithms, the next stage is developing the robot's motion-control behaviour.

Path planning provides a sequence of positions that the robot should follow.

Motion control determines how the robot moves from its current position toward those positions.

The motion package contains algorithms for testing the relationship between the planned path, robot pose, velocity commands and actual robot movement.

The current development includes:

- `pd_motion_planner.py`
- `pure_pursuit.py`

## 8.1 PD-Based Motion Planner

A Proportional-Derivative (PD) controller is a feedback-control method.

It calculates a control response based on:

- Present error.
- Rate of change of error.

The general control equation is:

\[
u(t)=K_p e(t)+K_d\frac{de(t)}{dt}
\]

Where:

- \(u(t)\): Control output.
- \(e(t)\): Current error.
- \(K_p\): Proportional gain.
- \(K_d\): Derivative gain.

In mobile robotics, position and orientation errors can be used to calculate suitable motion commands.

The controller continuously compares the target state with the current robot state.

It then generates control commands to reduce the error.

## 8.2 Pure Pursuit Algorithm

Pure Pursuit is a geometric path-tracking algorithm.

It allows the robot to follow a predefined path by selecting a target point ahead of its current position.

This target is called the lookahead point.

The algorithm calculates the curvature required to reach that point.

For a differential-drive robot:

\[
\omega=v\kappa
\]

Where:

- \(\omega\): Angular velocity.
- \(v\): Linear velocity.
- \(\kappa\): Path curvature.

A commonly used geometric relationship is:

\[
\kappa=\frac{2y_L}{L_d^2}
\]

Where:

- \(y_L\): Lateral position of the lookahead point in the robot coordinate frame.
- \(L_d\): Lookahead distance.

Therefore:

\[
\omega=\frac{2vy_L}{L_d^2}
\]

The lookahead distance affects the tracking behaviour.

- Smaller lookahead: Tighter tracking, potentially more oscillation.
- Larger lookahead: Smoother tracking, potentially larger path deviations.

## 8.3 Motion Planning Workflow

```mermaid
flowchart TD

    A["Planned Path"]
    B["Current Robot Pose"]
    C["Pose and Path Comparison"]
    D["PD / Pure Pursuit Algorithm"]
    E["Calculate Position Error"]
    F["Calculate Orientation / Curvature"]
    G["Generate Velocity Commands"]
    H["Differential Drive Controller"]
    I["Robot Movement"]
    J["Odometry Feedback"]

    A --> C
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> B
```

## 8.4 Motion Testing

The motion algorithms are tested by observing how the robot moves between positions.

The important parameters to observe include:

- Current robot pose.
- Target pose.
- Linear velocity.
- Angular velocity.
- Position error.
- Orientation error.
- Path tracking error.
- Lookahead distance.

The objective is to understand how mathematical control equations influence actual robot movement.

This development stage establishes the foundation for integrating custom motion-control algorithms with autonomous navigation.

---

# PART VII – AUTONOMOUS NAVIGATION

# 9. Navigation Package

## Package: `diff_amr_navigation`

The navigation package integrates the components required for autonomous robot movement.

It uses the Nav2 framework to coordinate:

- Global path planning.
- Local path tracking.
- Costmap generation.
- Path smoothing.
- Robot behavior.
- Recovery operations.
- Waypoint following.
- Navigation lifecycle management.

The objective is to allow the robot to move autonomously toward a target position while considering environmental obstacles and its current localization.

## 9.1 Package Directory Structure

```text
diff_amr_navigation/
│
├── behavior_tree/
│   └── simple_navigation_w_replanning_and_recovery.xml
│
├── config/
│   ├── controller_server.yaml
│   ├── planner_server.yaml
│   ├── smoother_server.yaml
│   ├── waypoint_follower.yaml
│   ├── behavior_server.yaml
│   └── bt_navigator.yaml
│
├── diff_amr_navigation/
│   └── waypoint_following.py
│
├── launch/
│
├── CMakeLists.txt
└── package.xml
```

## 9.2 Waypoint Following

File:

```text
diff_amr_navigation/waypoint_following.py
```

This program provides waypoint-based robot movement.

A waypoint represents a target position and orientation.

A waypoint can contain:

- X coordinate.
- Y coordinate.
- Orientation.

The program provides target poses to the navigation system.

The robot then attempts to reach the specified positions through the configured navigation stack.

The current implementation generates random target positions to test the robot's navigation behaviour.

This is useful for testing repeated navigation between different locations.

---

# 10. Nav2 Configuration Architecture

The navigation package contains YAML configuration files for the different Nav2 servers.

Each server performs a dedicated task.

## 10.1 Controller Server

Configuration:

```text
config/controller_server.yaml
```

The controller server is responsible for tracking the path generated by the global planner.

The project configures a Pure Pursuit-based controller.

The controller calculates the velocity commands required to follow the planned path.

### Important Configuration Parameters

**Lookahead Distance**

Determines how far ahead the controller selects a target point on the path.

**Local Costmap**

Provides information about nearby obstacles and the robot's immediate environment.

**Obstacle Layer**

Processes sensor observations to identify obstacles.

**Inflation Layer**

Expands obstacle regions by adding a cost around them.

This provides a safety margin around obstacles.

**Robot Footprint**

Defines the robot's physical footprint for collision checking.

**Progress Checker**

Checks whether the robot is making sufficient progress toward its target.

**Goal Checker**

Determines whether the robot has reached the goal within the configured position and orientation tolerances.

### Controller Architecture

```mermaid
flowchart TD

    A["Global Planned Path"]
    B["Controller Server"]
    C["Pure Pursuit Controller"]
    D["Local Costmap"]
    E["Obstacle Layer"]
    F["Inflation Layer"]
    G["Robot Footprint"]
    H["Progress Checker"]
    I["Goal Checker"]
    J["Velocity Commands"]
    K["Robot Controller"]

    A --> B
    B --> C
    D --> C
    E --> D
    F --> D
    G --> D
    H --> B
    I --> B
    C --> J
    J --> K
```

## 10.2 Planner Server

Configuration:

```text
config/planner_server.yaml
```

The planner server generates a global path from the robot's current position to the target position.

The configuration includes a GridBased planner using the A* search algorithm.

### Global Costmap

The global costmap represents the environment used for global path planning.

It contains different layers.

**Static Layer**

Uses the previously generated occupancy grid map.

**Obstacle Layer**

Adds obstacle information from sensor observations.

**Inflation Layer**

Adds additional costs around obstacles.

This encourages the planner to maintain clearance from obstacles.

### Planner Workflow

```mermaid
flowchart TD

    A["Robot Current Pose"]
    B["Navigation Goal"]
    C["Global Costmap"]
    D["Static Layer"]
    E["Obstacle Layer"]
    F["Inflation Layer"]
    G["GridBased Planner"]
    H["A* Search"]
    I["Global Path"]

    A --> G
    B --> G

    D --> C
    E --> C
    F --> C

    C --> G
    G --> H
    H --> I
```

The Nav2 planner server uses the configured planner plugin to generate the path.

The standalone A* implementation developed in `diff_amr_planning` and the A* planner plugin used by Nav2 are separate implementations, even though they use the same general search algorithm.

## 10.3 Smoother Server

Configuration:

```text
config/smoother_server.yaml
```

The smoother server improves the geometric quality of the planned path.

Path smoothing reduces unnecessary sharp changes and improves path continuity.

This can help the robot follow the path more smoothly.

The smoother operates on the generated path and produces a refined version for subsequent execution.

### Smoother Workflow

```mermaid
flowchart LR

    A["Planner Server"]
    B["Initial Global Path"]
    C["Smoother Server"]
    D["Smoothed Path"]
    E["Controller Server"]

    A --> B
    B --> C
    C --> D
    D --> E
```

## 10.4 Waypoint Follower

Configuration:

```text
config/waypoint_follower.yaml
```

The waypoint follower manages navigation through multiple target positions.

The configured loop rate is:

```yaml
loop_rate: 20
```

This controls the frequency at which the waypoint follower checks and processes waypoint-related operations.

It allows the robot to execute a sequence of navigation goals.

## 10.5 Behavior Server

Configuration:

```text
config/behavior_server.yaml
```

The behavior server provides recovery and auxiliary behaviours.

The configured behaviors include:

**Spin**

Allows the robot to rotate around its current position.

**Back Up**

Commands the robot to move backward.

**Wait**

Allows the robot to pause for a specified duration.

These behaviors can be used when the navigation system encounters conditions requiring recovery or additional actions.

### Behavior Architecture

```mermaid
flowchart TD

    A["Behavior Server"]

    A --> B["Spin"]
    A --> C["Back Up"]
    A --> D["Wait"]

    B --> E["Robot Rotation"]
    C --> F["Reverse Motion"]
    D --> G["Temporary Pause"]
```

## 10.6 Behavior Tree Navigator

Configuration:

```text
config/bt_navigator.yaml
```

The BT Navigator manages the execution of navigation tasks using Behavior Trees.

It connects the navigation task to the different Nav2 servers.

The navigation process includes:

- Path planning.
- Path following.
- Recovery operations.
- Replanning.
- Goal checking.

The BT Navigator uses the configured Behavior Tree XML file.

### Behavior Tree File

```text
behavior_tree/
simple_navigation_w_replanning_and_recovery.xml
```

This file defines the navigation execution logic.

The behavior tree coordinates the actions performed by the navigation system.

It can execute planning and control operations and trigger recovery behaviours when required.

The configured navigation behaviour includes replanning and recovery.

---

# 11. Navigation Launch Architecture

The navigation launch file integrates the Nav2 servers and their corresponding configurations.

It launches the following components:

| Node / Server | Responsibility |
|---|---|
| nav2_controller | Executes the controller server |
| nav2_planner | Executes the planner server |
| nav2_smoother | Executes the smoother server |
| nav2_behaviors | Executes recovery behaviours |
| nav2_bt_navigator | Executes navigation behavior trees |
| waypoint_follower | Manages waypoint navigation |
| nav2_lifecycle_manager | Manages navigation server lifecycles |

The launch file also passes the configured Behavior Tree XML file through the BT tree path parameter.

## 11.1 Lifecycle Management

Nav2 uses lifecycle nodes to manage the initialization and operation of its servers.

The navigation lifecycle manager controls the configured server list.

The configured nodes include:

- Controller Server.
- Planner Server.
- Smoother Server.
- BT Navigator.
- Behavior Server.
- Waypoint Follower.

### Lifecycle Management Sequence

The lifecycle manager performs the necessary transitions to bring the navigation components into an active state.

The general lifecycle sequence is:

```mermaid
stateDiagram-v2

    [*] --> Unconfigured

    Unconfigured --> Inactive: Configure

    Inactive --> Active: Activate

    Active --> Inactive: Deactivate

    Inactive --> Unconfigured: Cleanup

    Unconfigured --> [*]: Shutdown
```

### Lifecycle Sequence Diagram

```mermaid
sequenceDiagram

    participant L as Lifecycle Manager
    participant P as Planner Server
    participant C as Controller Server
    participant S as Smoother Server
    participant B as BT Navigator
    participant R as Behavior Server
    participant W as Waypoint Follower

    L->>P: Configure and Activate
    L->>C: Configure and Activate
    L->>S: Configure and Activate
    L->>B: Configure and Activate
    L->>R: Configure and Activate
    L->>W: Configure and Activate

    P-->>L: Lifecycle State
    C-->>L: Lifecycle State
    S-->>L: Lifecycle State
    B-->>L: Lifecycle State
    R-->>L: Lifecycle State
    W-->>L: Lifecycle State
```

The lifecycle manager ensures the required navigation components are brought into operation under centralized lifecycle management.

---

# 12. Complete Nav2 Navigation Architecture

The following diagram represents the main communication and processing relationships.

```mermaid
flowchart TB

    A["Navigation Goal"]

    subgraph LOCAL["Localization"]
        B["Map Server"]
        C["AMCL"]
        D["map → odom TF"]
    end

    subgraph PLANNING["Global Planning"]
        E["Global Costmap"]
        F["Planner Server"]
        G["A* Planner"]
    end

    subgraph CONTROL["Local Control"]
        H["Controller Server"]
        I["Pure Pursuit"]
        J["Local Costmap"]
    end

    subgraph NAV["Navigation Management"]
        K["BT Navigator"]
        L["Behavior Server"]
        M["Smoother Server"]
        N["Waypoint Follower"]
    end

    O["Twist Mux"]
    P["Diff Drive Controller"]
    Q["Robot"]
    R["Odometry and Sensors"]

    A --> K
    B --> C
    C --> D

    D --> E
    D --> J

    K --> F
    F --> E
    F --> G
    G --> M
    M --> H

    H --> I
    J --> I

    K <--> L
    K <--> N

    I --> O
    O --> P
    P --> Q

    Q --> R
    R --> C
    R --> J
```

---

# 13. Navigation Execution Workflow

The navigation process follows a coordinated sequence.

1. The user provides a navigation goal.
2. The BT Navigator receives the navigation request.
3. The planner server calculates a global path.
4. The smoother server refines the path.
5. The controller server receives the path.
6. The local costmap provides nearby obstacle information.
7. The Pure Pursuit controller calculates the required velocity commands.
8. Velocity commands are sent to the robot controller through the configured command interface.
9. The differential-drive controller operates the wheels.
10. Odometry and sensor information provide feedback.
11. The robot continues following the path.
12. The goal checker evaluates whether the robot has reached the destination.
13. If navigation encounters a recoverable failure, the behavior tree can execute recovery operations.
14. If required, the system replans the path.

### Navigation Activity Diagram

```mermaid
flowchart TD

    A([Start Navigation])
    B["Receive Goal"]
    C["Get Current Robot Pose"]
    D["Generate Global Path"]
    E["Smooth Path"]
    F["Follow Path"]
    G["Read Local Costmap"]
    H["Calculate Velocity"]
    I["Move Robot"]
    J["Check Goal Status"]
    K{"Goal Reached?"}
    L{"Navigation Failure?"}
    M["Execute Recovery Behavior"]
    N["Replan Path"]
    O([Navigation Complete])

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K

    K -- Yes --> O
    K -- No --> L

    L -- Yes --> M
    M --> N
    N --> D

    L -- No --> F
```

---

# PART VIII – SYSTEM INTEGRATION

# 14. Bringup Package

## Package: `diff_amr_bringup`

The bringup package acts as the central integration layer.

Its purpose is to start the different robot subsystems through a single launch command.

The main launch file is:

```text
simulated_robot.launch.py
```

It integrates the launch files from:

- `diff_amr_description`
- `diff_amr_controller`
- `diff_amr_localization`
- `diff_amr_navigation`

The main launch file starts the robot simulation, visualization, control, web interface, localization and autonomous navigation components.

## 14.1 Updated Bringup Architecture

```mermaid
flowchart TD

    A["diff_amr_bringup"]

    A --> B["simulated_robot.launch.py"]

    B --> C["Robot Description"]
    B --> D["Controller"]
    B --> E["Localization"]
    B --> F["Navigation"]

    C --> G["Gazebo Launch"]
    C --> H["RViz Display"]

    D --> I["Controller Launch"]
    D --> J["Web Control Launch"]

    E --> K["Global Localization Launch"]

    F --> L["Navigation Launch"]

    G --> M["Gazebo Simulation"]
    H --> N["RViz2"]
    I --> O["Robot Controllers"]
    J --> P["Web Teleoperation"]
    K --> Q["AMCL and Map Server"]
    L --> R["Nav2 Navigation Servers"]

    O --> S["Differential Drive Robot"]
    Q --> S
    R --> S
```

## 14.2 Final Execution Command

The complete integrated robot system is launched using:

```bash
ros2 launch diff_amr_bringup simulated_robot.launch.py
```

This is the primary system-level execution command.

It brings together the simulated environment, robot model, controller infrastructure, localization and navigation components.

---

# PART IX – COMPLETE UML AND SYSTEM ARCHITECTURE

# 15. System-Level Component Diagram

The following component diagram describes the relationships between the major ROS 2 packages.

```mermaid
flowchart TB

    subgraph BRINGUP["diff_amr_bringup"]
        A["System Launch Manager"]
    end

    subgraph DESCRIPTION["diff_amr_description"]
        B["Robot Model"]
        C["Gazebo Simulation"]
        D["RViz2 Visualization"]
    end

    subgraph CONTROLLER["diff_amr_controller"]
        E["ROS 2 Control"]
        F["Differential Drive Controller"]
        G["Twist Mux"]
        H["Web Control"]
    end

    subgraph MAPPING["diff_amr_mapping"]
        I["SLAM Toolbox"]
        J["Map Saver"]
    end

    subgraph LOCALIZATION["diff_amr_localization"]
        K["Map Server"]
        L["AMCL"]
    end

    subgraph PLANNING["diff_amr_planning"]
        M["A*"]
        N["Dijkstra"]
    end

    subgraph MOTION["diff_amr_motion"]
        O["PD Controller"]
        P["Pure Pursuit"]
    end

    subgraph NAVIGATION["diff_amr_navigation"]
        Q["Planner Server"]
        R["Controller Server"]
        S["Behavior Tree Navigator"]
        T["Behavior Server"]
        U["Smoother Server"]
        V["Waypoint Follower"]
    end

    A --> DESCRIPTION
    A --> CONTROLLER
    A --> LOCALIZATION
    A --> NAVIGATION

    B --> C
    B --> D

    C --> I
    I --> J

    J --> K
    K --> L

    M --> O
    N --> O

    L --> Q
    Q --> U
    U --> R
    R --> G
    S --> Q
    S --> R
    S --> T
    S --> V

    G --> F
    F --> C

    H --> G
```

# 16. End-to-End Robot Navigation Sequence Diagram

This sequence represents the main autonomous navigation process.

```mermaid
sequenceDiagram

    actor User
    participant RViz as RViz2
    participant BT as BT Navigator
    participant AMCL
    participant Planner as Planner Server
    participant Smooth as Smoother Server
    participant Controller as Controller Server
    participant Mux as Twist Mux
    participant Robot

    User->>RViz: Set Navigation Goal

    RViz->>BT: Send Navigation Goal

    AMCL-->>BT: Current Robot Pose

    BT->>Planner: Request Global Path
    Planner-->>BT: Planned Path

    BT->>Smooth: Smooth Path
    Smooth-->>BT: Refined Path

    BT->>Controller: Execute Path

    loop Path Following
        Controller->>Controller: Calculate Velocity
        Controller->>Mux: Publish Velocity Command
        Mux->>Robot: Selected Velocity
        Robot-->>AMCL: Sensor and Odometry Feedback
        Controller->>Controller: Evaluate Progress
    end

    Controller-->>BT: Navigation Result

    BT-->>RViz: Navigation Status

    RViz-->>User: Display Result
```

# 17. Complete Project Data Flow

```mermaid
flowchart TB

    A["Gazebo Environment"]

    A --> B["Simulated Sensors"]
    B --> C["LiDAR / IMU / Odometry"]

    C --> D["SLAM Toolbox"]
    D --> E["Occupancy Grid Map"]

    E --> F["Map Saver"]
    F --> G["Saved Map"]

    G --> H["Map Server"]
    H --> I["AMCL"]

    C --> I
    I --> J["Robot Pose"]

    J --> K["Global Planner"]
    G --> K

    K --> L["Global Path"]
    L --> M["Path Smoother"]
    M --> N["Controller"]

    N --> O["Velocity Command"]
    O --> P["Twist Mux"]
    P --> Q["Differential Drive Controller"]

    Q --> R["Robot Wheel Movement"]
    R --> A

    S["Web Teleoperation"] --> P
```

---

# PART X – DEVELOPMENT AND TESTING SUMMARY

# 18. Development Milestones

| No. | Development Component | Implementation |
|---|---|---|
| 1 | ROS 2 Workspace | Modular overlay workspace |
| 2 | Robot Description | URDF and Xacro |
| 3 | CAD Integration | STL meshes |
| 4 | Robot Visualization | RViz2 |
| 5 | Simulation | Gazebo |
| 6 | Sensor Integration | Gazebo-ROS Bridge |
| 7 | Motion Control | ROS 2 Control |
| 8 | Velocity Management | Twist Mux |
| 9 | Web Teleoperation | ROSbridge and Web Interface |
| 10 | System Integration | Bringup Launch |
| 11 | Environmental Mapping | SLAM Toolbox |
| 12 | Map Saving | Nav2 Map Server |
| 13 | Localization | AMCL |
| 14 | Path Planning | A* and Dijkstra |
| 15 | Motion Planning | PD and Pure Pursuit |
| 16 | Autonomous Navigation | Nav2 |
| 17 | Path Smoothing | Nav2 Smoother |
| 18 | Recovery Management | Nav2 Behavior Server |
| 19 | Behavior Coordination | Behavior Trees |
| 20 | Waypoint Navigation | Waypoint Follower |

# 19. Important ROS 2 Concepts Used

The project involves several important robotics and software engineering concepts.

| Concept | Application |
|---|---|
| ROS 2 Nodes | Independent functional processes |
| ROS 2 Topics | Sensor and velocity communication |
| ROS 2 Services | Request-response operations |
| ROS 2 Actions | Long-running navigation operations |
| TF2 | Coordinate transformation |
| URDF | Robot mechanical description |
| Xacro | Reusable robot description |
| QoS | Communication reliability and durability |
| ROS 2 Control | Hardware and controller abstraction |
| Occupancy Grid | Environmental representation |
| SLAM | Mapping and simultaneous localization |
| AMCL | Probabilistic localization |
| A* | Heuristic path search |
| Dijkstra | Cost-based path search |
| Pure Pursuit | Geometric path tracking |
| PD Control | Feedback control |
| Costmaps | Obstacle and navigation representation |
| Behavior Trees | Navigation task coordination |
| Lifecycle Nodes | Managed component initialization |
| ROSbridge | External application communication |

# 20. Conclusion

The Differential Drive AMR project demonstrates the development of a modular autonomous mobile robot software system using ROS 2.

The project begins with the mechanical and kinematic description of the robot using URDF and Xacro. CAD components are integrated into the robot model, which is subsequently deployed in Gazebo for simulation and RViz2 for visualization.

The motion-control infrastructure is developed using ROS 2 Control and differential-drive controllers. Twist Mux provides centralized velocity command management, while ROSbridge and a browser-based application provide manual robot teleoperation.

Environmental mapping is implemented using SLAM Toolbox, allowing the robot to generate occupancy grid maps from simulated sensor measurements.

AMCL is then used to estimate the robot's position within the previously generated map.

For path planning, A* and Dijkstra algorithms are implemented and tested using occupancy grid data. Motion-control algorithms, including PD-based control and Pure Pursuit, are developed to understand how a robot follows a planned trajectory.

Finally, the Nav2 framework integrates global planning, local control, path smoothing, waypoint following, recovery behaviours and Behavior Tree-based navigation.

The `diff_amr_bringup` package provides centralized system integration, allowing the complete simulation and navigation infrastructure to be launched through a single ROS 2 launch command.

The resulting architecture establishes a foundation for understanding and developing autonomous mobile robot systems, from robot modelling and simulation to localization, planning, motion control and autonomous navigation.

**Primary execution command:**

```bash
ros2 launch diff_amr_bringup simulated_robot.launch.py
```

**Project Repository:**

https://github.com/svenkat934-byte/differential_drive_amr_workspace

**Project Development Scope:**

Robot Description → Simulation → Control → Mapping → Localization → Path Planning → Motion Planning → Autonomous Navigation.
