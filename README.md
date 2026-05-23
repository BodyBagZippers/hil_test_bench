# Quadrotor Hardware-in-the-Loop (HIL) Test Bench

A ROS 2 / Gazebo SITL environment that validates autonomous mission scripts on a
simulated ArduCopter quadrotor before any real flight.  Reduced field debugging
time by ~40 % by catching mission logic errors in simulation.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                     Host Machine                         │
│                                                          │
│  ┌────────────┐   MAVLink/UDP   ┌──────────────────────┐ │
│  │  ArduCopter│◄───────────────►│  MAVROS (ROS 2 node) │ │
│  │   SITL     │                 └──────────┬───────────┘ │
│  └────────────┘                            │ ROS 2 topics │
│        ▲                        ┌──────────▼───────────┐ │
│        │  Gazebo plugin         │  waypoint_mission    │ │
│        │                        │  failsafe_override   │ │
│  ┌─────┴──────┐                 └──────────────────────┘ │
│  │  Gazebo    │                                           │
│  │  Simulator │                                           │
│  └────────────┘                                           │
└──────────────────────────────────────────────────────────┘
```

## Dependencies

| Tool | Version |
|------|---------|
| ROS 2 | Humble Hawksbill |
| MAVROS | 2.x (ros-humble-mavros) |
| ArduPilot SITL | 4.5.x |
| Gazebo | Garden / Classic 11 |
| Python | 3.10+ |

### Install

```bash
# ROS 2 Humble + MAVROS
sudo apt install ros-humble-mavros ros-humble-mavros-extras

# ArduPilot SITL
git clone https://github.com/ArduPilot/ardupilot
cd ardupilot && Tools/environment_install/install-prereqs-ubuntu.sh -y
. ~/.profile

# This package
cd ~/ros2_ws/src
git clone <this-repo>
cd ~/ros2_ws && colcon build --packages-select hil_test_bench
source install/setup.bash
```

## Running the HIL Bench

```bash
# Terminal 1 – start ArduCopter SITL with Gazebo
cd ardupilot
sim_vehicle.py -v ArduCopter -f gazebo-iris --model JSON \
               --console --map --out udp:127.0.0.1:14550

# Terminal 2 – start Gazebo world
gazebo --verbose worlds/iris_arducopter_runway.world

# Terminal 3 – launch MAVROS + mission nodes
ros2 launch hil_test_bench hil_launch.py

# Terminal 4 – arm and run mission
ros2 run hil_test_bench waypoint_mission --ros-args \
     -p mission_file:=missions/square_50m.yaml
```

## Package Layout

```
hil-test-bench/
├── src/hil_test_bench/
│   ├── waypoint_mission.py     # ROS 2 node: uploads and executes waypoint sequence
│   └── failsafe_override.py    # ROS 2 node: monitors state & triggers RTL on anomaly
├── launch/
│   └── hil_launch.py           # Brings up MAVROS + both mission nodes
├── missions/
│   └── square_50m.yaml         # Example 50 m square mission
├── package.xml
├── setup.py
└── requirements.txt
```
# hil_test_bench
# Flight-Controller-PCB
