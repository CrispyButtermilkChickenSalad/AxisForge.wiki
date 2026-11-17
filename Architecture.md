# Architecture

```mermaid
flowchart LR
    G[G-code] --> P[Parser + motion planner]
    P --> E[Motion executor]
    P --> S[Sync path / sync worker]
    E --> UR[UR ROS 2 driver] --> Arm[UR16e]
    S --> UR
    E -->|micro-ROS serial| Port[Portenta extruder]
    Bed[bed_probe / load-cell probe] --> Surf[bed_surface mesh bed_probe.yaml]
    Surf --> P
    ALPS[ALPS load cell] --> Bed
    Bridge[Bridge dashboard :8080] <-->|rosbridge, HTTP :8081| S
    Bridge <--> Klipper[Klipper/Moonraker master]
    Klipper --> MCU[Extruder, heater and sensor MCUs]
```

## Packages (`src/`)

- `print_control` - parser, planner (IK via the custom UR16e DH model),
  `bed_surface`, executor, probing (`bed_probe`, `load_cell_bed_probe`,
  `bridge_bed_probe`, `load_cell_contact`), `alps_load_calibration`,
  `sync_path`/`sync_runtime`/`sync_clock` (Klipper-timed execution),
  `robot_ownership` (single-owner lock), `probe_control`, TCP configuration.
- `extrusion_control` - serial bridge to the Portenta extruder (standalone mode).
- `axisforge_bringup` - launch files and YAML (`ur_master.yaml`,
  `bed_probe.yaml`, `load_cell_bed_probe.yaml`, `bridge_bed_probe.yaml`,
  `alps_load_calibration.yaml`).
- `models/ur16e` - custom UR16e kinematics (installed by `scripts/install_ur_models.sh`).
- `docker/` - container entrypoints (`bridge.sh`, `sync-worker.sh`, `robot-connection.sh`).

## Modes

1. **Standalone:** AxisForge plans and executes G-code and extrusion itself.
2. **Klipper master / robot follower:** Klipper owns timing and E; the sync
   worker replays a timed joint trajectory at the mapped master time and never
   publishes extrusion commands. Both modes share the robot ownership lock so
   only one controller can move the arm.

## Frames

The physical bed frame and height surface come from completed probing. Dashboard
grids allow 2..9 points per axis (default 3 x 3). The nozzle offset is configured
in `ur_master.yaml` and editable from **Setup & calibration**; it is a
tool0-relative translation, not a pendant TCP or Base position.

G-code XYZ maps through the saved bed placement and surface. A/B/C are offsets
from the configured Base-frame nozzle RPY; bed yaw does not rotate their
reference. The local WSL dashboard reports measured-joint FK in Base and print
coordinates; missing/incompatible physical calibration keeps print XYZ unknown.

## Host layouts

The bridge and worker must share a host monotonic clock. Klipper/Moonraker may
run on another host, or locally alongside them. A single host removes a network
hop but not bridge orchestration, MCU connectivity or the need to validate
timing. The current Windows PC runs Linux services in WSL and its browser
natively; this is not a hard-real-time guarantee.
