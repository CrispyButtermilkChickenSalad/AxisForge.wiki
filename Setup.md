# Setup

## Docker (recommended, Linux host)

```bash
cp .env.example .env   # if present; otherwise create .env (never commit it)
docker compose up -d --build dev
docker compose exec dev axisforge-build
docker compose --profile klipper up -d      # rosbridge, sync worker, dashboard
```

Minimal `.env`:

```ini
ROBOT_IP=<ur-controller-ip>
MOONRAKER_URL=http://<klipper-host>:7125
AXISFORGE_SYNC_ENABLE=1
LOCAL_UID=1000
LOCAL_GID=1000
```

Containers use host networking (ROS DDS and UR reverse ports). Recreate the
bridge after changing `.env`:
`docker compose --profile klipper up -d --no-deps --force-recreate bridge`.
Place the Bridge checkout at `Klipper-AxisForge-Bridge/`.

## Native install (Ubuntu 22.04)

1. Real-time kernel (Ubuntu Pro `pro enable realtime-kernel`), reboot.
2. ROS 2 Humble.
3. UR ROS 2 driver.
4. `python3 -m venv --system-site-packages .venv && pip install -r requirements.txt -c docker/constraints.txt`.
5. `scripts/install_ur_models.sh` (custom UR16e models).
6. `scripts/microros.sh` (micro-ROS agent for the Portenta).
7. `scripts/build.sh` then source `install/setup.bash`.

## First run

```bash
scripts/ur_ros2_driver.sh                    # terminal 1: UR driver
ros2 launch axisforge_bringup ur_master.launch.py   # terminal 2
scripts/open_dashboard.py                    # opens http://localhost:8080
```

Then, in the dashboard, **Setup & calibration > Connect robot**, power on the
arm manually, start External Control, select Remote Control, speed 100%.

Native Windows is not supported for these ROS nodes: `fcntl`, `termios` and
`os.killpg` are used. Linux services can run in WSL while browsers and other
applications remain native Windows.

## Current Windows PC / WSL installation

Ubuntu 22.04 hosts the workspace at `/home/axisforge/AxisForge`, with the Bridge
vendored at `Klipper-AxisForge-Bridge/`. Windows Explorer can open
`\\wsl.localhost\Ubuntu-22.04\home\axisforge\AxisForge`.
Use the **AxisForge Dashboard** Windows shortcut for **http://127.0.0.1:8080**.
Its launcher is `C:\Users\user\AxisForge-WSL\Open-AxisForge.ps1`; it keeps WSL
alive and starts the existing Compose services.

The stack provides the dashboard (8080), worker (8081), passive robot connection
service (8082) and rosbridge (9090). Keep control APIs on loopback. Mirrored WSL
networking is configured on this PC; it is not permission to expose these
unauthenticated services or open the firewall broadly.

This is a local deployment description, not a claim that the source checkout
already contains every Windows-specific change. The PC uses reviewed/pinned UR
packages and the guarded controller overlay. Do not bypass its version or
library checks. Motion remains disabled with `AXISFORGE_SYNC_ENABLE=0` pending
physical commissioning; robot/Moonraker addresses must be confirmed. Starting
the dashboard alone does not start the robot driver or command heaters.

In the Klipper-synchronized workflow, Klipper owns extrusion; the Portenta
micro-ROS extrusion agent is not its substitute. For detailed setup controls,
heated probing, ALPS calibration and recovery, use the shared
[Bridge reference](https://github.com/CrispyButtermilkChickenSalad/Klipper-AxisForge-Bridge/wiki/Bed-probing-and-calibration).

## One host or two?

Either layout still needs the bridge to coordinate the robot with Klipper.
Keeping Klipper/Moonraker local can remove hotspot transport jitter, but does
not fix software stalls or establish reliable long prints.

Local Klipper must connect to the actual extruder, heater and sensor MCU(s);
Ethernet to the UR16e alone is insufficient. USB under WSL needs supported
passthrough (for example usbipd), plus reconnect and timing validation. An
onboard MiniPad MCU is not necessarily exposed over a usable USB interface.
Do not migrate the hardware connection until its accessibility is confirmed.
