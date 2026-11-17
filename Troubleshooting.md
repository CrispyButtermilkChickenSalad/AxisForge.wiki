# Troubleshooting

| Symptom | Check |
| --- | --- |
| `roboticstoolbox.models.DH has no attribute UR16e` | Run `scripts/install_ur_models.sh`; the stock pip package lacks the custom model. |
| IK tolerance failure | Check the installed UR16e model, saved nozzle TCP, physical bed frame and requested path. Do not mask the error by relaxing guards. |
| Robot will not move | Check ownership of `.axisforge-robot-control.lock`, External Control, Remote Control, 100% speed, fresh joints, normal safety state and the trajectory controller. Do not delete the lock while an owner is active. |
| Dashboard cannot see Klipper | Correct `MOONRAKER_URL` in the launching environment and recreate the bridge container. Trust only the needed client in Moonraker, or configure `MOONRAKER_API_KEY`. Restart alone does not reload Compose environment. |
| Probe rejects start | Check the exact readiness error. Cold mode requires heaters off and nozzle below 50 C. Heated mode requires matching manually set targets, the configured stable soak, and a heat-compatible surface. Nozzle must be clean and unloaded. |
| Z search is rejected | Review descent from the current adjusted pose, not Home; an earlier attempt may already have lowered it. Full-path safety-limit queries must succeed. |
| Mesh fails or cannot return | The prior complete map is preserved. Stop cancels motion; lost feedback, unsafe load or an unconfirmed stop prevents automatic return. Retry is a fresh routine, not a lift/resume command. |
| Print XYZ is unknown | Complete physical homing/mesh, check TCP/model/bed compatibility and coverage, and wait until probing stops. Simulation does not establish a physical frame. |
| TCP angles differ from the pendant | Dashboard Base R/P/Y are Euler angles, not pendant rotation-vector RX/RY/RZ; verify the selected pendant TCP as well. A/B/C are saved-orientation offsets, not raw joints. |
| ALPS measurement or save fails | Use actual stable scale grams, unload before Save and inspect the reported Klipper error. Accepted grams are single-use; restart to correct them. Save restarts Klipper. Raw-count limits and the grams input range are not force ratings. |
| Old G-code tilts incorrectly | Old A was pitch; migrate with `scripts/migrate_gcode_a_to_b.py`. |

## Heartbeat timeout versus clock alignment

Heartbeat reply deadlines (normally 500 ms with a strict 1 s watchdog during
heat/motion) are different from the clock-alignment guard (normally 10 ms).
Cold, non-actuating robot preflight has a guarded 3 s lease and bounded retries;
this is not permission to delay replies during a print.

The implementation separates heartbeat, clock and status traffic, drains
Moonraker notifications continuously, and keeps expensive work out of heartbeat
acknowledgements. Inspect last/max exchange latency, retries/recovery, bridge
event-loop delay and worker lock/renewal diagnostics. A timeout does not by
itself identify the network as the cause.

The 17 November stationary validation exceeded 10 ms alignment at approximately
246 seconds: 10.13 ms including 4.18 ms measurement uncertainty. That is a known
clock issue, not a retrieved log of an earlier heartbeat timeout. A full
synchronized print remains unvalidated.

Same-host Klipper/Moonraker can remove the hotspot hop and reduce transport jitter;
it cannot guarantee watchdog or clock success. Software blocking, CPU contention,
WSL/Windows scheduling and sleep/suspend remain possible causes. Keep the bridge,
and validate long stationary runs before supervised physical trials. A local
Klipper host still needs supported connectivity to all extrusion/heater/sensor
MCUs, not just Ethernet to the robot.

See the
[Bridge operations reference](https://github.com/CrispyButtermilkChickenSalad/Klipper-AxisForge-Bridge/wiki/Operations-and-recovery)
and
[detailed calibration and recovery reference](https://github.com/CrispyButtermilkChickenSalad/Klipper-AxisForge-Bridge/wiki/Bed-probing-and-calibration).
