Welcome to the AxisForge wiki!

ROS 2 Humble workspace that drives a UR16e as a 6-DOF 3D-printing robot, with Portenta extrusion, an ALPS load-cell bed probe and an optional Klipper master via the [Klipper-AxisForge Bridge](https://github.com/CrispyButtermilkChickenSalad/Klipper-AxisForge-Bridge/wiki).

- [Architecture](Architecture)
- [Setup](Setup)
- [Workflow](Workflow)
- [Troubleshooting](Troubleshooting)

**Axis convention:** X/Y/Z are linear mm; A/B/C are absolute degrees about X/Y/Z (orientation = RPY(roll+A, pitch+B, yaw+C)). The old "A = pitch" is now **B**; migrate old G-code with `scripts/migrate_gcode_a_to_b.py`.
