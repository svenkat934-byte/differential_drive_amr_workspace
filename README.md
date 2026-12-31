# differential_drive_amr_workspace
# Differential Drive Autonomous Mobile Robot (AMR)
## ROS 2 Project – Technical Documentation

**GitHub Repository:**  
https://github.com/svenkat934-byte/differential_drive_amr_workspace

**Project Type:** Autonomous Mobile Robot (AMR)  
**Robot Configuration:** Differential Drive  
**Framework:** ROS 2  
**Simulation:** Gazebo  
**Robot Description:** URDF / Xacro  
**Visualization:** RViz2  
**Communication:** ROS 2 Topics, Services, Actions and ROSbridge  
**Programming Languages:** C++, Python, XML, YAML, JavaScript, HTML and CSS

---

# 1. Project Introduction

The Differential Drive Autonomous Mobile Robot (AMR) project is developed using ROS 2 with a modular, package-oriented software architecture.

The project aims to develop a differential-drive mobile robot capable of operating in a simulated environment, supporting robot visualization, motion control, sensor integration and web-based teleoperation.

The software is organized into independent ROS 2 packages, with each package responsible for a particular functionality.

The overall architecture follows a modular design approach, allowing individual components to be developed, tested, maintained and integrated independently.

The project uses a ROS 2 overlay workspace named:

`differential_drive_amr_workspace`

The workspace acts as the primary development environment for the AMR software.

## 1.1 Project Objectives

- Develop a differential-drive robot model using URDF and Xacro.
- Integrate CAD-designed robot components using STL meshes.
- Configure robot physical properties, including mass, inertia and collision geometry.
- Simulate the robot in Gazebo.
- Visualize the robot model and TF frames using RViz2.
- Implement differential-drive motion control using ROS 2 Control.
- Configure velocity command management using Twist Mux.
- Integrate simulated sensors through Gazebo-ROS communication.
- Develop a browser-based robot teleoperation interface.
- Integrate individual ROS 2 packages through a centralized bringup package.

---

# 2. ROS 2 Workspace Architecture

## 2.1 Workspace Creation

The development workspace was created using the standard ROS 2 workspace structure.

**Step 1: Create the workspace**

```bash
mkdir -p differential_drive_amr_workspace/src
```

**Step 2: Navigate to the source directory**

```bash
cd differential_drive_amr_workspace/src
```

The `src` directory contains all the ROS 2 packages developed for the AMR project.

## 2.2 ROS 2 Package Creation

The project uses two ROS 2 package build systems:

- `ament_cmake`: Used for C++-oriented ROS 2 packages and packages using CMake.
- `ament_python`: Used for Python-based ROS 2 packages.

### Packages created using ament_cmake

```bash
ros2 pkg create --build-type ament_cmake diff_amr_bringup

ros2 pkg create --build-type ament_cmake diff_amr_controller

ros2 pkg create --build-type ament_cmake diff_amr_description

ros2 pkg create --build-type ament_cmake diff_amr_localization

ros2 pkg create --build-type ament_cmake diff_amr_mapping

ros2 pkg create --build-type ament_cmake diff_amr_motion

ros2 pkg create --build-type ament_cmake diff_amr_msgs

ros2 pkg create --build-type ament_cmake diff_amr_navigation

ros2 pkg create --build-type ament_cmake diff_amr_planning

ros2 pkg create --build-type ament_cmake diff_amr_utils
```

### Packages created using ament_python

```bash
ros2 pkg create --build-type ament_python diff_amr_py_examples

ros2 pkg create --build-type ament_python diff_amr_scripts
```

## 2.3 Package Responsibilities

| Package | Build Type | Responsibility |
|---|---|---|
| diff_amr_bringup | CMake | Centralized system integration and launch |
| diff_amr_controller | CMake | Robot motion controller configuration |
| diff_amr_description | CMake | URDF, Xacro, meshes and simulation |
| diff_amr_localization | CMake | Robot localization |
| diff_amr_mapping | CMake | Environment mapping |
| diff_amr_motion | CMake | Motion-related functionality |
| diff_amr_msgs | CMake | Custom ROS 2 interfaces |
| diff_amr_navigation | CMake | Autonomous navigation |
| diff_amr_planning | CMake | Motion and path planning |
| diff_amr_utils | CMake | Common utility components |
| diff_amr_py_examples | Python | Python-based ROS 2 examples |
| diff_amr_scripts | Python | Python utility scripts |

*Note: This documentation covers the implementation completed so far. The remaining packages will be documented in subsequent sections.*

---

# 3. System Architecture

The project follows a modular ROS 2 architecture.

Each package performs a dedicated function and communicates with other packages through ROS 2 interfaces.

## 3.1 High-Level Software Architecture

```mermaid
flowchart TB

    A["Differential Drive AMR Workspace"]

    A --> B["Robot Description"]
    A --> C["Robot Controller"]
    A --> D["System Bringup"]

    B --> E["URDF / Xacro"]
    B --> F["CAD Meshes"]
    B --> G["Gazebo Simulation"]
    B --> H["RViz Visualization"]

    C --> I["ros2_control"]
    C --> J["Diff Drive Controller"]
    C --> K["Twist Mux"]
    C --> L["Web Teleoperation"]

    D --> M["Simulation Launch"]
    M --> B
    M --> C

    G --> N["Gazebo-ROS Bridge"]
    N --> O["Sensor Communication"]

    L --> P["ROSbridge WebSocket"]
    P --> Q["Browser Interface"]
```

---

# 4. Robot Description Package

## Package: `diff_amr_description`

The robot description package contains the complete robot model and the resources required to visualize and simulate the differential-drive robot.

It defines the robot's mechanical structure, physical properties, sensor mounting positions, simulation configurations and visualization resources.

The robot model is developed using the Unified Robot Description Format (URDF) and its macro extension Xacro.

## 4.1 Package Directory Structure

The package contains the following main directories:

```text
diff_amr_description/
│
├── launch/
│   ├── display.launch.py
│   └── gazebo.launch.py
│
├── meshes/
│   └── diff_amr_robot/
│       ├── base_link.stl
│       ├── camera.stl
│       ├── dock.stl
│       ├── imu.stl
│       ├── left_wheel.stl
│       ├── lidar.stl
│       ├── right_wheel.stl
│       ├── toplid.stl
│       └── caster.stl
│
├── models/
│
├── photos/
│
├── rviz/
│   └── display.rviz
│
├── urdf/
│   ├── *.urdf
│   └── *.xacro
│
├── worlds/
│   ├── small_house
│   └── small_warehouse
│
├── CMakeLists.txt
└── package.xml
```

The actual directory structure may contain additional files and subdirectories.

## 4.2 CAD Mesh Integration

The robot's mechanical components are designed using CAD software and exported into STL format.

These STL files are integrated into the robot model through URDF/Xacro.

The major mechanical components include:

| Component | Purpose |
|---|---|
| Base Link | Main robot chassis |
| Left Wheel | Left-side locomotion |
| Right Wheel | Right-side locomotion |
| Caster | Additional mechanical support |
| Top Lid | Upper chassis enclosure |
| LiDAR | Environment scanning |
| IMU | Inertial measurement |
| Camera | Visual sensing |
| Dock | Docking-related mechanical component |

The meshes are used to represent the physical appearance of the robot.

URDF/Xacro also defines their associated collision and inertial properties.

## 4.3 URDF and Xacro Integration

URDF (Unified Robot Description Format) describes the robot's physical and kinematic structure.

It defines:

- Links
- Joints
- Joint types
- Visual geometry
- Collision geometry
- Inertial properties
- Sensor mounting positions

Xacro extends URDF by introducing reusable macros, properties, parameters and conditional expressions.

This makes the robot description easier to maintain and modify.

### Robot Link and Joint Structure

```mermaid
flowchart TD

    A["base_footprint"]
    A --> B["base_link"]

    B --> C["left_wheel_link"]
    B --> D["right_wheel_link"]
    B --> E["caster_link"]

    B --> F["lidar_link"]
    B --> G["imu_link"]
    B --> H["camera_link"]

    B --> I["toplid_link"]
    B --> J["dock_link"]
```

*Conceptual robot structure. Actual link names and parent-child relationships are defined by the robot's URDF/Xacro files.*

### Physical Properties

Each robot link can contain:

**1. Visual Geometry**

Defines how the robot component appears in RViz and Gazebo.

**2. Collision Geometry**

Defines the geometry used for collision detection and physical interaction.

**3. Inertial Properties**

Defines the physical characteristics of the component.

These include:

- Mass
- Center of mass
- Inertia tensor

**4. Joint Properties**

Defines the relationship between connected links.

For the differential-drive robot, the wheel joints are configured as continuous joints to support unrestricted wheel rotation.

## 4.4 ROS 2 Control and Sensor Plugins

The robot description also integrates the simulation-related plugins and ROS 2 Control configuration.

These components provide the interface between the robot's physical model and the ROS 2 control architecture.

The integration includes:

- Differential-drive wheel control.
- Joint state interfaces.
- Sensor simulation.
- LiDAR integration.
- IMU integration.
- Camera integration.
- Gazebo simulation plugins.

The robot model therefore acts as the foundation for simulation, sensing and motion control.

---

# 5. Robot Visualization Using RViz2

## Launch File: `display.launch.py`

The display launch file is responsible for loading the robot description and visualizing the robot in RViz2.

### Execution Command

```bash
ros2 launch diff_amr_description display.launch.py
```

### Nodes Involved

**1. Robot State Publisher**

The `robot_state_publisher` node receives the robot description and joint states.

It calculates and publishes the robot's link transformations through TF.

The main purpose is to maintain the robot's kinematic transform tree.

**2. Joint State Publisher GUI**

The `joint_state_publisher_gui` node provides a graphical interface to modify movable joint positions.

This allows manual testing of the robot's joints, including wheel rotation.

**3. RViz2**

RViz2 provides a graphical environment to visualize:

- Robot model.
- TF frames.
- Robot links.
- Joint configurations.
- Sensor data.
- Coordinate frames.

### Visualization Data Flow

```mermaid
flowchart TD

    A["URDF / Xacro"]
    A --> B["Robot Description"]

    B --> C["robot_state_publisher"]

    D["joint_state_publisher_gui"]
    D --> C

    C --> E["TF: Robot Link Transformations"]

    E --> F["RViz2"]

    B --> F
```

### Execution Workflow

1. The launch file processes the URDF/Xacro robot description.
2. The robot description is passed to `robot_state_publisher`.
3. `joint_state_publisher_gui` provides joint position information.
4. Robot link transformations are published.
5. RViz2 loads the configured display settings.
6. The complete robot model is visualized.

The RViz configuration is maintained in:

```text
diff_amr_description/rviz/display.rviz
```

---

# 6. Gazebo Robot Simulation

## Launch File: `gazebo.launch.py`

After validating the robot model in RViz2, the next step is to deploy the robot into a simulated environment.

Gazebo is used to simulate the robot's interaction with its environment.

The simulation includes:

- Robot spawning.
- Physical simulation.
- Collision detection.
- Wheel movement.
- Sensor simulation.
- Environmental interaction.

### Execution Command

Open a separate terminal:

```bash
ros2 launch diff_amr_description gazebo.launch.py
```

### Simulation Environments

The description package contains world resources, including:

- Small House
- Small Warehouse

These environments provide different simulation scenarios for testing the robot.

### Robot Spawning Workflow

The Gazebo launch file performs the following operations:

1. Launches Gazebo with the selected world.
2. Processes the robot description.
3. Passes the robot description to the spawning mechanism.
4. Spawns the robot into the Gazebo environment.
5. Starts the Gazebo-ROS communication bridge.
6. Establishes communication for configured sensor and simulation topics.

### Gazebo-ROS Communication

The `ros_gz_bridge` package provides communication between Gazebo and ROS 2.

It allows simulation data to be exchanged between the Gazebo environment and ROS 2 nodes.

The configured bridge supports communication for:

| Data | Purpose |
|---|---|
| Clock | Simulation time synchronization |
| Laser Scan | LiDAR sensor measurements |
| IMU | Inertial sensor measurements |
| Camera | Camera sensor information |

The actual ROS 2 topic names and message types depend on the bridge configuration.

### Simulation Architecture

```mermaid
flowchart TB

    A["ROS 2 Launch System"]

    A --> B["Gazebo Simulator"]
    A --> C["Robot Description"]

    B --> D["Selected World"]
    C --> E["Spawn Robot"]

    E --> B

    B --> F["Simulated Sensors"]
    F --> G["Gazebo Transport"]

    G <--> H["ros_gz_bridge"]

    H <--> I["ROS 2 Topics"]

    I --> J["LiDAR"]
    I --> K["IMU"]
    I --> L["Camera"]
    I --> M["Clock"]
```

At this stage, the robot model is successfully deployed into the simulation environment and its sensor communication is established through the configured bridge.

---

# 7. Robot Controller Package

## Package: `diff_amr_controller`

After successfully testing the robot model in RViz2 and Gazebo, the next development stage is robot motion control.

The controller package contains the configurations and launch files required to manage the robot's differential-drive motion.

It integrates ROS 2 Control, the differential-drive controller, joint-state broadcasting, Twist Mux and web-based teleoperation.

## 7.1 Package Directory Structure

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

The web interface resources are maintained separately in the web-control component.

## 7.2 ROS 2 Control Configuration

### Configuration File

`diff_amr_controllers.yaml`

This YAML file defines the controller manager configuration and the parameters required by the robot controllers.

Two primary controllers are configured.

**1. Differential Drive Controller**

Controller type:

```yaml
diff_drive_controller:
  type: diff_drive_controller/DiffDriveController
```

The differential-drive controller manages the left and right wheel joints to achieve the required robot motion.

Its configuration includes:

| Parameter | Purpose |
|---|---|
| Publish Rate | Frequency for publishing controller state information |
| Wheel Separation | Distance between the left and right wheel contact centers |
| Wheel Radius | Effective radius of the driving wheels |
| Cmd Vel Timeout | Maximum permitted age of a velocity command |
| Linear X | Linear velocity limits |
| Angular Z | Angular velocity limits |

The controller converts the commanded linear and angular velocities into appropriate left and right wheel velocities.

**2. Joint State Broadcaster**

Controller type:

```yaml
joint_state_broadcaster:
  type: joint_state_broadcaster/JointStateBroadcaster
```

The joint-state broadcaster publishes the state information of the robot's joints.

It makes joint positions, velocities and other available state interfaces accessible through ROS 2 topics.

This information is useful for:

- Robot visualization.
- Joint monitoring.
- Odometry-related controller operation.
- Robot state feedback.

## 7.3 Differential-Drive Motion Principle

A differential-drive robot uses two independently controlled driving wheels.

By controlling the velocity of the left and right wheels, the robot can move forward, backward and rotate.

The relationship between wheel velocities and robot motion is:

**Linear velocity:**

\[
v = \frac{v_R+v_L}{2}
\]

**Angular velocity:**

\[
\omega = \frac{v_R-v_L}{b}
\]

Where:

- \(v\) = Robot linear velocity.
- \(\omega\) = Robot angular velocity.
- \(v_R\) = Right wheel linear velocity.
- \(v_L\) = Left wheel linear velocity.
- \(b\) = Wheel separation.

The controller uses these relationships to convert robot velocity commands into wheel velocities.

---

# 8. Velocity Command Management – Twist Mux

The controller package also includes Twist Mux configuration files.

Twist Mux is used to manage multiple velocity command sources and select which command should control the robot.

In an AMR system, multiple sources may request robot movement.

For example:

- Web-based teleoperation.
- Navigation system.
- Autonomous motion controller.
- Safety-related stop commands.

Allowing all these sources to publish directly to the same final velocity topic can create command conflicts.

Twist Mux solves this problem by providing centralized velocity command selection.

## 8.1 Configuration Files

### A. twist_mux_topics.yaml

This file defines the velocity command inputs.

It specifies:

- Input topic names.
- Priority levels.
- Message timeout settings.
- Velocity command sources.

The multiplexer selects the eligible command source according to the configured priorities.

### B. twist_mux_locks.yaml

This file defines the lock inputs.

Locks are used to prevent motion when a configured safety or operational condition is active.

For example, a safety stop can lock the velocity command output.

The lock mechanism helps prevent unwanted robot movement.

## 8.2 Velocity Command Architecture

```mermaid
flowchart TD

    A["Web Teleoperation"]
    B["Navigation System"]
    C["Autonomous Motion"]
    D["Safety Stop"]

    A --> E["Twist Mux"]
    B --> E
    C --> E
    D --> E

    F["Priority Configuration"]
    G["Lock Configuration"]

    F --> E
    G --> E

    E --> H["Selected Velocity Command"]
    H --> I["/cmd_vel"]
    I --> J["Differential Drive Controller"]
    J --> K["Left Wheel"]
    J --> L["Right Wheel"]
```

The final velocity topic shown above represents the intended control architecture; the actual topic names and remappings are determined by the launch and YAML configurations.

---

# 9. Controller Launch Integration

## Launch File: `controller.launch.py`

This launch file starts the robot controller components.

It launches the following controller spawners:

1. Joint State Broadcaster Spawner.
2. Wheel Controller Spawner.

### Execution Command

```bash
ros2 launch diff_amr_controller controller.launch.py
```

### Controller Startup Workflow

```mermaid
sequenceDiagram

    participant L as Controller Launch
    participant M as Controller Manager
    participant J as Joint State Broadcaster
    participant D as Diff Drive Controller
    participant R as Robot

    L->>M: Start Controller Manager
    L->>J: Spawn Joint State Broadcaster
    J->>M: Load and Activate
    L->>D: Spawn Wheel Controller
    D->>M: Load and Activate
    M->>R: Access Wheel Interfaces
    R-->>M: Joint State Feedback
```

Once the controllers are loaded and activated, the robot can receive velocity commands through the configured differential-drive controller interface.

---

# 10. Web-Based Robot Teleoperation

The project includes a browser-based teleoperation interface that allows the robot to be controlled through a web application.

The web interface communicates with ROS 2 through ROSbridge WebSocket.

This architecture separates the user interface from the ROS 2 control system.

## 10.1 Web Interface Components

The web application contains three primary files:

```text
diff_amr_web_control/
│
└── web/
    ├── app.js
    ├── index.html
    └── style.css
```

**index.html**

Defines the structure of the web application.

**style.css**

Defines the appearance and layout of the web interface.

**app.js**

Implements the JavaScript functionality and ROSbridge communication.

It establishes a WebSocket connection and communicates with ROS 2 topics to transmit velocity commands.

## 10.2 ROSbridge WebSocket

ROSbridge provides an interface through which external applications can communicate with ROS 2.

The web application uses a WebSocket connection to interact with ROSbridge.

The communication architecture is:

```mermaid
flowchart TD

    A["User"]
    A --> B["Web Browser"]

    B --> C["index.html"]
    C --> D["app.js"]
    C --> E["style.css"]

    D <--> F["WebSocket Connection"]

    F <--> G["ROSbridge WebSocket Server"]

    G <--> H["ROS 2 Communication"]

    H --> I["Velocity Command Topic"]

    I --> J["Twist Mux"]

    J --> K["Diff Drive Controller"]

    K --> L["Robot Wheels"]
```

The browser generates velocity commands based on user input.

JavaScript publishes the commands through the ROSbridge WebSocket connection.

ROS 2 receives these commands and routes them through the configured velocity management and controller architecture.

## 10.3 Python HTTP Web Server

The web interface is served using Python's built-in HTTP server.

The launch file uses `ExecuteProcess` to execute the HTTP server as a separate process.

### Python Launch Configuration

```python
web_server = ExecuteProcess(
    cmd=[
        "python3",
        "-m",
        "http.server",
        "8000",
        "--directory",
        web_directory,
        "--bind",
        "0.0.0.0",
    ],
    output="screen",
)
```

### Parameter Explanation

| Parameter | Description |
|---|---|
| python3 | Executes the Python interpreter |
| -m http.server | Runs Python's built-in HTTP server module |
| 8000 | Web server port |
| --directory | Specifies the directory containing website files |
| --bind 0.0.0.0 | Allows connections through available network interfaces |

The web server makes the website accessible through a browser.

For example:

```text
http://<ROBOT_IP_ADDRESS>:8000
```

The ROSbridge WebSocket server is accessed through its configured WebSocket address and port.

The HTTP server and WebSocket server have different responsibilities:

- HTTP server: Delivers the website files.
- ROSbridge: Provides communication between the browser and ROS 2.

---

# 11. Web Control Launch Integration

## Launch File: `web_control.launch.py`

This launch file integrates the web application with the ROS 2 communication system.

It performs the following operations:

1. Starts the ROSbridge WebSocket server.
2. Launches the Python HTTP web server.
3. Starts the Twist Mux launch configuration.
4. Loads the velocity command topic configuration.
5. Loads the velocity lock configuration.

The web application can then communicate with the ROS 2 system through the WebSocket connection.

### Web Control Architecture

```mermaid
flowchart TB

    A["web_control.launch.py"]

    A --> B["rosbridge_websocket_launch.xml"]
    A --> C["Python HTTP Server"]
    A --> D["Twist Mux Launch"]

    B --> E["WebSocket Server"]
    C --> F["Browser Interface"]

    F <--> E

    E <--> G["ROS 2 Topics"]

    D --> H["Velocity Multiplexer"]
    G --> H

    H --> I["Diff Drive Controller"]
```

This integration provides a web-based interface for sending motion commands to the simulated robot.

---

# 12. Centralized System Integration – Bringup Package

## Package: `diff_amr_bringup`

The bringup package acts as the central integration layer of the AMR software architecture.

Instead of manually launching every package separately, a centralized launch file is used to start the required components.

This reduces the complexity of system execution and ensures that the robot's simulation, controller and web-control components are launched together.

## 12.1 Main Bringup Launch File

The main launch file is:

`simulated_robot.launch.py`

The launch file integrates launch descriptions from the following packages:

**From diff_amr_description:**

- Gazebo launch.
- RViz display launch.

**From diff_amr_controller:**

- Controller launch.
- Web-control launch.

The Gazebo launch receives the selected simulation world as an argument.

For the current integration, the selected environment is `small_house`.

## 12.2 Bringup Architecture

```mermaid
flowchart TB

    A["diff_amr_bringup"]

    A --> B["simulated_robot.launch.py"]

    B --> C["diff_amr_description"]
    B --> D["diff_amr_controller"]

    C --> E["gazebo.launch.py"]
    C --> F["display.launch.py"]

    D --> G["controller.launch.py"]
    D --> H["web_control.launch.py"]

    E --> I["Gazebo Simulator"]
    F --> J["RViz2"]

    G --> K["Controller Manager"]
    H --> L["ROSbridge"]
    H --> M["Web Server"]
    H --> N["Twist Mux"]

    I --> O["Simulated Robot"]
    K --> O
    N --> K

    M --> P["Web Browser"]
    P <--> L
```

## 12.3 Complete System Execution

The complete simulated robot system is started through the bringup package.

### Execution Command

```bash
ros2 launch diff_amr_bringup simulated_robot.launch.py
```

The launch file starts the integrated system components.

### Expected System Startup

| Component | Responsibility |
|---|---|
| Gazebo | Robot simulation and environment |
| RViz2 | Robot visualization |
| Robot State Publisher | Robot TF transformations |
| Joint State Broadcaster | Joint state publishing |
| Diff Drive Controller | Differential-drive motion control |
| Twist Mux | Velocity command selection |
| ROSbridge | Browser-to-ROS communication |
| Python HTTP Server | Web application hosting |

The exact startup behavior depends on the launch dependencies and process configuration.

---

# 13. Complete System Communication Architecture

The following diagram represents the overall architecture developed up to the current implementation stage.

```mermaid
flowchart TB

    subgraph WS["ROS 2 Overlay Workspace"]
        
        subgraph DESC["diff_amr_description"]
            A["URDF / Xacro"]
            B["CAD Meshes"]
            C["Gazebo Worlds"]
            D["Robot State Publisher"]
            E["Gazebo Simulation"]
            F["RViz2"]
        end

        subgraph CTRL["diff_amr_controller"]
            G["Controller Manager"]
            H["Joint State Broadcaster"]
            I["Diff Drive Controller"]
            J["Twist Mux"]
        end

        subgraph WEB["Web Control"]
            K["Web Application"]
            L["HTTP Server"]
            M["ROSbridge WebSocket"]
        end

        subgraph BRINGUP["diff_amr_bringup"]
            N["Centralized Launch"]
        end

    end

    N --> E
    N --> F
    N --> G
    N --> J
    N --> L
    N --> M

    A --> D
    B --> A
    C --> E

    E <--> G
    G --> H
    G --> I

    K <--> L
    K <--> M

    M <--> J
    J --> I
    I --> E
```

---

# 14. Current Development Milestone

The following functionality has been covered in the current implementation stage.

| No. | Development Area | Status |
|---|---|---|
| 1 | ROS 2 overlay workspace creation | Completed |
| 2 | Modular ROS 2 package creation | Completed |
| 3 | CAD mesh integration | Implemented |
| 4 | URDF/Xacro robot description | Implemented |
| 5 | RViz2 robot visualization | Implemented |
| 6 | Gazebo world integration | Implemented |
| 7 | Robot spawning in Gazebo | Implemented |
| 8 | Gazebo-ROS sensor communication | Implemented |
| 9 | Differential-drive controller configuration | Implemented |
| 10 | Joint State Broadcaster configuration | Implemented |
| 11 | Twist Mux configuration | Implemented |
| 12 | ROSbridge WebSocket integration | Implemented |
| 13 | Browser-based teleoperation interface | Implemented |
| 14 | Centralized robot bringup launch | Implemented |

*Status describes the implementation stages reported in this documentation, not an independent code audit.*

---

# 15. Conclusion

The initial development phase establishes the foundation of the Differential Drive AMR software system.

A modular ROS 2 overlay workspace has been created, with separate packages for robot description, motion control, system integration and other future functionalities.

The robot's CAD components have been integrated into a URDF/Xacro-based model, enabling visualization in RViz2 and deployment into Gazebo.

The controller architecture introduces ROS 2 Control and differential-drive motion control, while Twist Mux provides centralized velocity command management.

Furthermore, ROSbridge WebSocket and a Python HTTP server establish communication between the ROS 2 environment and a browser-based teleoperation interface.

Finally, the `diff_amr_bringup` package integrates the individual components through a centralized launch system.

This architecture provides the foundation for the next development stages, including localization, mapping, autonomous navigation, motion planning and other advanced AMR functionalities.

**Current milestone: Robot Description + Gazebo Simulation + Motion Controller + Web Teleoperation + Centralized Bringup.**

---

**Project Repository:**  
https://github.com/svenkat934-byte/differential_drive_amr_workspace
