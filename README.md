# Mavlink_Simulink

A Simulink interface to fly MAVLink quadrotors (PX4) from a ground computer. A controller
written in Simulink runs on the computer, reads the drone's state over MAVLink, and sends back
position, velocity, attitude or rate-and-thrust commands in offboard mode. The same model works
with a drone simulated in Gazebo and with a real drone over Wi-Fi.

Built at ISR (Instituto Superior Técnico) to move control algorithms quickly from simulation
to flight tests in the lab's indoor arena, without writing onboard code.

## What's in it

| Path | What it is |
|---|---|
| `start.m` | Entry point. Asks how the drone is connected, sets the IP addresses, ports and sample times, then opens `PX4_Control.slx` |
| `PX4_Control.slx` | Top-level model: dashboard buttons (ARM, TAKEOFF, LAND, DISARM, kill), takeoff altitude, an example position controller and its reference |
| `lib/Blocks.slx` | Block library: receive and decode drone messages, send reference commands (position/velocity or attitude/rates plus thrust), arm, disarm, land, switch to offboard mode, and stream motion-capture data (OptiTrack or Qualisys) to the drone in NED |
| `aux/gazebo-launch_dsor-multirotors-local.sh` | Launch several PX4 SITL instances in Gazebo on this computer |
| `aux/gazebo-launch_dsor-multirotors.sh` | Same, for a shared simulation server: ports offset per user via `PX4_START_PORT` |
| `aux/setup.sh` | One-time setup of a user account on the shared server: per-user ROS, Gazebo and PX4 ports in `~/.bashrc` |

## Requirements

- MATLAB and Simulink. The library uses the MAVLink serializer/deserializer blocks (UAV
  Toolbox), UDP send/receive blocks (DSP System Toolbox) and Simulink Dashboard push buttons.
  Opening the model tells you if any toolbox is missing.
- For simulation: a [PX4-Autopilot](https://github.com/PX4/PX4-Autopilot) source tree built
  for SITL with Gazebo Classic (`make px4_sitl_default gazebo`).
- For real flights: a PX4 drone reachable over Wi-Fi, and a motion-capture system for
  indoor position.

## Usage

### 1. Start the drone (simulated or real)

**Gazebo on this computer:** copy `aux/gazebo-launch_dsor-multirotors-local.sh` into the root of
your PX4-Autopilot tree and run it there:

```bash
./gazebo-launch_dsor-multirotors-local.sh -n 2          # two Iris quadrotors
./gazebo-launch_dsor-multirotors-local.sh -h            # all options
```

On its first run it patches PX4's start-up files (`ROMFS/.../init.d-posix`) to stream the
messages the interface needs, then builds PX4 and starts Gazebo.

**Gazebo on a shared server:** run `aux/setup.sh` once in your home folder on the server,
then use `aux/gazebo-launch_dsor-multirotors.sh` the same way, with `-a <your computer's IP>`.

**Real drone:** power it on and connect it to the same network (router or the drone's own
access point).

### 2. Open the interface

In MATLAB, from the repository root:

```matlab
start
```

Pick the connection type and enter the drone ID:

| Option | Connection | Ports |
|---|---|---|
| 1 | Gazebo on this computer | Remote 14580 + ID − 1, local 14540 + ID − 1 |
| 2 | Gazebo on a remote server (asks for its IP and your user ID there) | Remote 25000 + 100 × UID + 20 + ID − 1 |
| 3 | Wi-Fi, station mode (drone joins a router, IP 192.168.1.(240 + ID)) | 15000 + ID |
| 4 | Wi-Fi, access-point mode (drone creates a hotspot, IP 192.168.4.1) | Remote 14555, local 14550 |

`start.m` then opens `PX4_Control.slx`. Run the model and use the dashboard buttons to arm,
take off, hand over to the controller, land and disarm.

### 3. Write your own controller

Replace the `Controller` subsystem in `PX4_Control.slx` with your own, and build new models
from the blocks in `lib/Blocks.slx`.

## Known issue

In `start.m`, option 3 uses the drone ID to build the IP address before asking for it. Enter
the ID in the workspace first (`ID = 1;`) or move the `input` line up.

## License

BSD 3-Clause. See [LICENSE](LICENSE).
