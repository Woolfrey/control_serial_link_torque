# Serial Link Torque Control

This repository demonstrates torque control of serial link robots. The inverse dynamics for a serial link robot are modelled as:

```math
    \boldsymbol{\tau} = \mathbf{M}(\mathbf{q})\ddot{\mathbf{q}} + \mathbf{n}(\mathbf{q},\dot{\mathbf{q}})
```

where:
- $\boldsymbol{\tau}\in\mathbb{R}^\mathrm{n}$ are the joint torques,
- $\mathbf{q},\dot{\mathbf{q}}, \ddot{\mathbf{q}} \in\mathbb{R}^\mathrm{n}$ is the joint configuration, velocity, and acceleration,
- $\mathbf{M}(\mathbf{q})\in\mathbb{R}^\mathrm{n\times n}$ is the inertia matrix, and
- $\mathbf{n}(\mathbf{q},\dot{\mathbf{q}})\in\mathbb{R}^\mathrm{n}$ is a vector of Coriolis, centripetal, gravitational, and damping torques.

<p align="center">
    <img src="../doc/iiwa.gif"   height="270" width="auto" loading="lazy"/>
    <img src="../doc/panda.gif"  height="270" width="auto" loading="lazy"/>
    <img src="../doc/sawyer.gif" height="270" width="auto" loading="lazy"/>
</p>

[RobotLibrary](https://github.com/woolfrey/software_robot_library) provides the fundamental modeling and control algorithms, and my custom [ROS2 action servers](https://github.com/woolfrey/server_serial_link) provide an interface & coordination layer which sends joint torque commands to the robot.

```mermaid
    flowchart TD
    
    %% Definitions
    
    library[Robot Library]
    server[Action Server]
    client[Action Client]
    robot[Robot]
    
    %% Relationships
    
    library --->|algorithms| server
    client ---> |coordinates| server
    server ---> |joint torque| robot
```

It primarily serves as an example of how the [serial link action server](https://github.com/woolfrey/server_serial_link) and [serial link action client](https://github.com/woolfrey/client_serial_link) repositories I developed can be coordinates to enable a robot to perform real-time control tasks.

It enables both direct joint feedback control (known as 'computed torque control'), and Cartesian control of the endpoint (known as 'resolved acceleration control').

## Overview

There are 2 main demonstrations in this repository:

1. Trajectory tracking, both in joint, and Cartesian space, and
2. Following a transform with the endpoint of the arm.

### Trajectory Tracking

This demo uses the `TrackJointTrajectory` and `TrackCartesianTrajectory` actions defined in the [interface repository](https://github.com/woolfrey/interface_serial_link). There are YAML files which define waypoints and wayposes in the `config/` folder. These are loaded at runtime and used to generate a dictionary of actions that the robot can perform.

Typing the name of the action in to the console will send that particular objective to the action server which will compute real-time feedback control for trajectory tracking.

Upon completion it prints a statistical summary of the performance results.

<p align="center"/>
    <img src="../doc/trajectory_tracking.gif" width="800" height="auto" loading="lazy" />
</p>

#### Joint Trajectory Tracking

A trajectory class generates a cubic spline using the `config/<robot_model>/joint_configurations.yaml` as support points. The action server queries the desired state and then sends it to the controller which computes the required joint torque to achieve it.

#### Cartesian Trajectory Tracking

A trajectory class generates a _Cartesian_ spline using wayposes defined in `config/<robot_model>/endpoint_poses.yaml`. It generates a the desired pose, twist, and acceleration for the defined endpoint of the robot arm. The controller then uses these to simultaneously generate the feedback control, and optimise the joint torques to achieve it.

### Following a Transform

This demo uses the `FollowTransform` action defined in the [interface repository](https://github.com/woolfrey/interface_serial_link). A custom node (also defined in the interface repo) publishes an interactive transform that can be moved around in RViz. The controller computes closed-loop feedback control to follow it.

This demo also utilizes the `TrackJointTrajectory` action to move the robot between its `home` and `ready` configurations as defined in `config/<robot_model>/joint_configurations.yaml`.

<p align="center"/>
    <img src="../doc/trajectory_tracking.gif" width="800" height="auto" loading="lazy" />
</p>

## Installation

The aim is to have a folder structure something like this:

```
workspace/
    ├── software_robot_library/
    └── ros2/
        ├── client_serial_link/
        ├── control_serial_link_torque/
        ├── interface_serial_link/
        ├── mujoco_ros/
        └── server_serial_link/
```

### 1. Install RobotLibrary

1.1 Clone:
```
https://github.com/Woolfrey/software_robot_library.git
```

1.2 Build and install:

```
    cmake -B build -DROBOT_LIBRARY_BUILD=SerialLink
    cmake --build build -j$(nproc)
    sudo cmake --install build
```

### 2. Clone and build ROS2 repositories

2.1 Navigate back to root:

```
    cd ~/workspace
    mkdir ros2 && cd ros2
```

2.2 Clone:

```
    git clone https://github.com/Woolfrey/client_serial_link.git
    git clone https://github.com/Woolfrey/interface_serial_link.git
    git clone https://github.com/Woolfrey/server_serial_link.git
    git clone https://github.com/Woolfrey/mujoco_ros2.git # OPTIONAL
```

2.3 Build:

```
    colcon build
```

2.4 Check:

```
    ros2 pkg list
```

You should see:

```
mujoco_ros2
...
serial_link_action_client
serial_link_action_server
serial_link_interfaces
serial_link_torque_control
```

### Repository layout

```
control_serial_link_torque/
    ├── CITATION.cff
    ├── CMakeLists.txt
    ├── config/                             # Control parameters, and dictionaries of joint, cartesian actions
    ├── doc/
    ├── launch/                             # Launch files
    ├── launch_follow_transform.sh          # Bash script for launching client & server
    ├── launch_trajectory_tracking.sh       # Bash script for launching client & server
    ├── LICENSE
    ├── model/                              # URDF and XML files for different robots
    ├── package.xml
    ├── README.md
    ├── rviz/                               # RViz configuration files for different scenarios
    └── src/
        └── joint_command_relay.cpp         # For sending commands to the mujoco_ros2 package
```

## Usage

### MuJoCo package

```
    ros2 launch serial_link_torque_control mujoco.py model:=<robot>
```

Replace `<robot>` with:

- `iiwa14` (default),
- `panda`, and
- `sawyer`

### Trajectory tracking

```
    ./launch_trajectory_tracking.sh <robot>
```

If you type `options` in the command window you should see the list of actions loaded from the YAML files in `config/<robot>/`.

In general start from the `ready` position, then try `up`, `down`, `left`, `right`, `round`, etc.

> [!TIP]
> You can stop the robot at any time by hitting the `Enter` key.

### Follow transform

```
    ./launch_follow_transform.sh <robot>
```

It loads joint trajectories, which you can see with `options`.

Move the robot in to the `ready` configuration.

Move the interactive marker close to the endpoint transform of the robot, then type `follow`. You can move it around and the robot will follow it (obviously!).

### Configuration

In the `config/` folder
0.5
#### control_parameters.yaml

| Parameter | Default | Purpose |
|-----------|---------|---------|
| cartesian_velocity_gain | multiple | Scales the effort the robot exerts to reduce the error between the desired endpoint velocity and actual |
| cartesian_pose_gain | multiple | Scales the effort the robot exerts to try and reduce the position and orientation error of the endpoint |
| frequency | 500 | The rate (in hertz) that the feedback control is computed and published at |
| joint_position_gains | multiple | Scales the effort that the robot exerts to reduce error between desired and actual configuration |
| joint_velocity_gains | multiple | Scales the effort that the robot exerts to reduce error between desired and actual joint velocities |
| manipulability_threshold | 0.001 | A boundary for approaching singular configurations when controlling the endpoint |
| max_joint_acceleration | Limits how fast the joints are permitted to accelerate |

These are specific to the quadratic programming (QP) solver that is used to optimise the joint control:

| Parameter | Default | Purpose |
|-----------|---------|---------|
| barrier_reduction_rate | 0.001 | How fast the slope of the constraint barriers shrink when using the interior point method |
| initial_barrier_scalar | 500.0 | Initial magnitude of the slope for constraint barriers in the interior point method |
| maximum_iterations | 5 | How many times the solver will repeat to minimise the objective function of the QP problem. Higher is more accurate, but slower |
| method | "active set" | Which solver to use. Alternate is "interior point". Active set is generally faster. |
| minimum_step_size | 0.001 | Solver terminates when change in decision variable is below this value. Smaller is more accurate, but slower |
| solver_fraction_time | 0.8 | A percentage of the control frequency that the solver has to find a solution. Should be > 0 but < 1. The solver time limit ensures the control frequency can be maintained. |

#### tolerances.yaml

| Parameter | Default | Purpose |
|-----------|---------|---------|
| timeout | 0.1 | If the desired transform in the `FollowTransform` action is not published within this time, the action will abort. |
| joint | multiple | The maximum permissible joint position error. |
| pose : position | 0.2 | Maximum position error norm [m] permissible, otherwise the action will abort. |
| pose : orientation | 1.0 | Maximum orientation error [rad] permissible, otherwise the action will abort. |
| twist : linear | 0.5 | Maximum linear velocity error [m/s] permissible, otherwise the action will abort. |
| twist : angular | 1.0 | Maximum angular velocity error [rad/s] permissible, otherwise the action will abort. |

## Details

This diagram contains more detailed information about the different modules and what information is being passed between them to make this demonstration work.

```mermaid
    flowchart BT
    
    %% Definitions

    subgraph RobotLibrary
        model[Model]
        controller[Controller]
        trajectory[Trajectory <br> Generator]
    end
    
    subgraph ROS2
        server[Action <br> Server]
        client[Action <br> Client]
        updater[Model <br> Updater]
    end
    
    robot[Robot]

    %% Relationships

    client ---> |goal| server  
    controller ---> |control <br> algorithms| server
    trajectory ---> |reference <br> state| server
    server ---> |result| client
    server ---> |joint <br> torque| robot
    robot ---> |joint <br> state| updater
    updater ---> |updates| model
    model ---> |dynamics| controller
```

## License




