Welcome to the AxisForge wiki!

ROS 2 Humble workspace that drives a UR16e as a 6-DOF 3D-printing robot, with Portenta extrusion, an ALPS load-cell bed probe and an optional Klipper master via the [Klipper-AxisForge Bridge](https://github.com/CrispyButtermilkChickenSalad/Klipper-AxisForge-Bridge/wiki).

- [Architecture](Architecture)
- [Setup](Setup)
- [Workflow](Workflow)
- [Dashboard calibration and telemetry](https://github.com/CrispyButtermilkChickenSalad/Klipper-AxisForge-Bridge/wiki/Bed-probing-and-calibration)
- [Troubleshooting](Troubleshooting)

**Axis convention:** X/Y/Z are linear mm; A/B/C are absolute degree offsets from
the configured Base-frame nozzle RPY: roll+A, pitch+B, yaw+C. The old "A = pitch"
is now **B**; migrate old G-code with `scripts/migrate_gcode_a_to_b.py`.

The Windows PC runs Linux services in WSL Ubuntu 22.04 and uses its native browser
at **http://127.0.0.1:8080**. Its live TCP panels and reduced Setup text are local
changes, not yet pushed to application source. Physical printing and long-duration
synchronization on this PC are not validated.
