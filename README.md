# Joystick control and manual override

A joystick sends axes and button states. The Jazzy pipeline turns them into
a forward speed and a turn rate, then sends a timestamped command to the
selected controller. Where that command goes depends on how you start the module.

## Choose a route

| Use case | Output | Consumer |
| --- | --- | --- |
| Direct control in Open-PiRobot | `/cmd_vel` | STM32 driver |
| Manual override with Nav2 | `/cmd_vel/joystick_stamped` | Navigation velocity selector |
| Standalone defaults | `/cmd_vel/joystick_stamped` | An external selector or test subscriber |

From the Open-PiRobot root, connect a controller and check discovery before
starting the joystick. For direct control, use this with Nav2 stopped.

```bash
./Open-PiRobot.sh check teleoperation
./Open-PiRobot.sh create teleoperation
./Open-PiRobot.sh logs teleoperation
```

When starting both modules, select `nav teleoperation` together. If Nav2
is already running, use `./Open-PiRobot.sh create teleoperation --variant teleoperation=navigation`.
Releasing manual priority can resume an active navigation goal.

## Trace the input

Inspect `/joy` first. The default enable button is index 9, with axis 1 for
forward motion and axis 2 for yaw. Verify these indices on your controller.
`/cmd_vel/joystick_raw` carries the intermediate command. The physical output
uses `TwistStamped`. Check the selected output topic before diagnosing the base.

The [standalone configuration](config/params.yaml) is mounted at
`/ws/config/params.yaml`. The parent overrides it through `PIROBOT_TELEOP_CONFIG`.
Compose needs the parent `interfaces/` build context. Stop with
`./Open-PiRobot.sh stop teleoperation`.

## Test without a joystick

After building the image, run this from the module directory.

```bash
docker run --rm --network none -e ROS_DOMAIN_ID=173 -v "$PWD/tests:/tests:ro" open-pi-joystick-img:jazzy python3 /tests/smoke_launch.py
```

[Open-PiRobot](https://github.com/EmDonato/Open-PiRobot) · [System architecture](https://github.com/EmDonato/Open-PiRobot/blob/main/docs/architecture.md)
