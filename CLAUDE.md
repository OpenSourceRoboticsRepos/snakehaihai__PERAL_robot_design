# CLAUDE.md

Design files and ROS 2 (Humble) software of PERAL, a spherical robot whose natural
rocking tilts a Livox Mid-360 and so enlarges its coverage of the floor (ICRA 2026).

## Layout

- `haloball_16cm/haloball`: colcon workspace of the 16 cm robot. `FAST_LIO` (ROS 2 port,
  `config/mid360.yaml`), `livox_ros_driver2`, `haloball_bringup` (`base_link_tf` turns
  `/Odometry` into `/odom`; `odometry_simulator.py` publishes a fixed motion, it is not
  driven by `/cmd_vel`), `mpc_controller` (acados, inputs v and w), `wheels_velocity_msgs`.
- `haloball_25cm/haloball`: workspace of the 25 cm robot of the paper. `nmpc_acados`
  (inputs are wheel speeds; reference advanced by time).
- `haloball_25cm/csv data collected`: recorded odometry on figure-8, oval and circle; these are
  the data of Figs. 3 and 4 of the paper (`docker/tracking_error.py` gives the same curves).
- `*/microros_esp32*`: PlatformIO firmware with wheel PID. `* documentation`: CAD, datasheets.

No code superimposes an oscillation on the commands: the excitation is the passive rocking of
the shell. The controllers are MPC; the paper describes a PID at 100 Hz.

## Build and run without Docker

`setup_acados.sh`, then `create_solver.sh` (expects the workspace in `~/haloball`), then `build.sh`.

## Docker (replication)

- `Dockerfile`: ROS 2 Humble, Livox-SDK2, acados at the pinned commit, both controllers, FAST-LIO.
- `docker/run_demo.sh`: closed loop of both controllers (`closed_loop.py`, own kinematic
  simulator), FAST-LIO on the authors' bags if `/data` is mounted, then `evaluate.py`.
- `docker/fetch_data.sh <data>`: figure-8 bags of PERAL and the Mecanum robot (578 MB, public Drive).
- `docker/map_metrics.py`: floor coverage of a map. Own metric; the Leica scan is not published.
