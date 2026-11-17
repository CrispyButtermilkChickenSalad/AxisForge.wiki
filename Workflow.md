# Workflow

## Klipper-synchronized printing

Klipper owns extrusion and the master timeline; AxisForge executes timestamped
robot trajectories. The bridge remains necessary even if both run on one PC.
Do not run the original file separately in Fluidd/Mainsail.

1. **Connect and check the robot.** Start the PC driver, complete pendant startup,
   select Remote Control, run External Control and set speed to 100%. Verify
   installed tool TCP and payload. Connect does not power or play the robot.
2. **Set AxisForge's nozzle TCP.** This is the tool0-to-nozzle translation, not
   the pendant TCP. Saving clears preflight; re-probe if the old map used a
   different offset.
3. **Prepare the load cell and bed.** Use verified ALPS calibration. If needed,
   the scale routine records manually entered grams into Klipper load-cell
   calibration; unload before Save, which turns heaters off and restarts Klipper.
   The older `alps_load_calibration.yaml`/two-weight logger procedure is not a
   substitute for this Klipper calibration.
4. **Home and probe.** Start above the bed centre, unloaded and clear. Confirm the
   surface, position Z, then confirm the front-left point. The completed physical
   map records bed placement and heights. Simulation never establishes a physical
   bed frame. Re-home when the bed moves.
5. **Upload to both**, then **Run preflight**. Selected heater tests run before
   targets are switched off for nonmoving robot IK/timing checks. Changed TCP,
   bed, heater/corner/clock choices or files require fresh preflight.
6. **Start synchronized job** reheats according to the file, approaches its entry
   and executes prequeued timed runs. Keep an operator and hardware E-stop
   available. Pause/resume and independent speed overrides are unsupported for
   this synchronized workflow.

The local dashboard places live Base/Print TCP coordinates between homing and
ALPS calibration on Setup, and directly above Klipper telemetry on the G-code
dashboard. Print XYZ requires a valid physical bed frame; A/B/C can be known
before homing. These panels are currently local application changes, not yet
pushed to source.

Detailed routines, settings, thermal requirements, recovery and frame semantics
are maintained in the
[Bridge calibration reference](https://github.com/CrispyButtermilkChickenSalad/Klipper-AxisForge-Bridge/wiki/Bed-probing-and-calibration)
to avoid conflicting copies. In particular, heated probing leaves manually set
Klipper targets unchanged after completion or Stop; ALPS calibration Save is a
different operation that turns heaters off and restarts Klipper.

See the current
[synchronization protocol and validation status](https://github.com/CrispyButtermilkChickenSalad/AxisForge/blob/main/docs/synchronized-jobs.md).
The stationary 17 November test exceeded the 10 ms alignment guard after about
246 seconds. It commanded neither heat nor robot motion and does not validate
a complete print.

## Standalone mode

Standalone AxisForge has separate extrusion/control and stop/resume behaviour.
Use its README and tools only when deliberately running that mode; do not apply
standalone resume instructions to Klipper-synchronized jobs. Older G-code using A
for pitch should be migrated with `scripts/migrate_gcode_a_to_b.py`.

## Tests

```bash
PYTHONPATH=src/print_control:src/extrusion_control python -m pytest src/print_control/test
```

Run inside the Docker `dev` container or a sourced ROS environment; some tests
need `control_msgs`, `ament_index_python` and the custom UR16e DH model.
Automated tests do not establish physical tracking accuracy or stop latency.
