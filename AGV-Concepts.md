Existing concepts in other AGV systems.

References
  - https://ardupilot.org/ardupilot/index.html
  - https://github.com/boston-dynamics/spot-sdk (TODO)
  - https://dev.px4.io/master/en/ (TODO)

Vehicle
  - RC receiver (unidirectional) + Telemetry radio (bidirectional) + GPS + sensors
  - Autopilot provides low-level autonomy and I/O

[RC Transmitter](https://ardupilot.org/rover/docs/gettit.html#channel-rc-transmitter-and-receiver)
  - Communicates with the vehicle over its RC link

[Ground Control Stations](https://ardupilot.org/rover/docs/common-choosing-a-ground-station.html#common-choosing-a-ground-station)
  - Communicates with the vehicle over its telemetry link
    - Adjust vehicle configuration
    - Control the vehicle
    - Create missions
    - Download and visualize mission logs
    - View vehicle state, including camera streams

[MavLINK](https://mavlink.io/en/)
  - A common protocol for the telemetry link

[Companion Computer](https://ardupilot.org/rover/docs/common-companion-computers.html)
  - Higher-level control software, sits above the autopilot
  - Can be on-board the vehicle or off-board

[Arming / Disarming](https://ardupilot.org/rover/docs/arming-your-rover.html#arming-your-rover)
  - Enables / disables motors
  - Performs pre-arm safety checks

[Control Modes](https://ardupilot.org/rover/docs/rover-control-modes.html)
  - Hold
    - Stop. Transition state for Arming / Disarming.
  - Manual
    - Steering and throttle via RC link.
    - Does not require a position estimate (e.g. GPS).
    - Commands are in local coordinate frame of the vehicle.
  - Steering
    - Lateral acceleration and vehicle speed via RC link.
    - Allows Object Avoidance
    - Does not require a position estimate (e.g. GPS)
    - Commands are in local coordinate frame of the vehicle.
  - Acro
    - Turn rate and vehicle speed via RC link.
    - Allows Object Avoidance.
    - Commands are in local coordinate frame of the vehicle.
  - Simple
    - Vehicle velocity, as a function of both stick deflections, via RC link.
    - Commands are in world coordinate frame (N/S/E/W) OR a  coordinate frame defined by the rover's pose at arm-time
  - Auto
    - Follows a pre-programmed mission that consists of  *navigation* commands (i.e. waypoints) and *do* commands  (e.g. camera trigger)
    - Missions created / monitored in Ground Station
    - Requires a position estimate (e.g. GPS)
  - Follow
    - Attempts to follow another device at a specified offset  (via vehicle-to-vehicle telemetry)
    - Requires a position estimate (e.g. GPS)
  - Guided
    - Navigates to a waypoint given by Ground Station or  Companion Computer
  - RTL
    - Navigates to home position (or where it was last  armed)
  - Smart RTL
    - Navigates to home position, using 'safe' paths recorded during previous operations

[Mission Commands](https://ardupilot.org/copter/docs/mission-command-list.html#mission-command-list)
  - Waypoint {lat, lon, angle, delay, hit radius} -- approach via straight line
  - Spline Waypoint {lat, lon, angle, delay, hit radius} -- approached via a spline
  - Loiter / Delay -- wait for duration, or until a wall clock time
  - Do Toggle Relay -- Toggle a digital output
  - Do Set Servo -- Move a servo to a particular PWM value
  - Return to Launch
  - ... more ...

[Vehicle Configuration](https://ardupilot.org/rover/docs/parameters.html#parameters)
  - Hundreds of configuration parameters (e.g. TURN_RADIUS)

[Object Avoidance](https://ardupilot.org/rover/docs/rover-object-avoidance.html#rover-object-avoidance)
  - Dodge (steer around obstacle)
  - Simple (come to a stop)

[Failsafes](https://ardupilot.org/rover/docs/rover-failsafes.html#rover-failsafes)
  - Radio Failsafe
  - Ground Station Failsafe
  - Battery Failsafe
  - Crash Failsafe

[Rally Points](https://ardupilot.org/rover/docs/common-rally-points.html)
  - Alternatives to Home position. Rover in RTL mode will return to closest Rally Point.

[Flight Time Recorder](https://ardupilot.org/rover/docs/common-flight-time-recorder.html)
  - Records the board's total flight time, total run time and number of times the board has been rebooted.

[Onboard Watchdog](https://ardupilot.org/rover/docs/common-watchdog.html#common-watchdog)
  - Reboots autopilot if it's misbehaving

