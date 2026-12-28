# dome_nav_msgs

ROS 2 interface definitions for `dome_nav`, the navigation layer of the Dome robot.

`dome_nav` is an `ament_python` package and cannot host rosidl interfaces itself, so they live here.

## Interfaces

### `action/ExploreArea`

Autonomous frontier exploration as a long-running, cancellable action. `dome_nav` serves it and the `dome_mission` sequencing layer calls it. Cancelling the goal stops exploration.

**Goal**

| Field | Type | Description |
|---|---|---|
| `map_name` | `string` | SLAM map to explore. Empty means the running session's map. |

**Result**

| Field | Type | Description |
|---|---|---|
| `outcome` | `uint8` | One of the constants below. |

| Constant | Value | Meaning |
|---|---|---|
| `EXPLORED_DONE` | 0 | No frontiers left; the space is fully surveyed. |
| `STOPPED` | 1 | Preempted by a cancel request. |
| `NO_TARGETS_BLOCKED` | 2 | Frontiers remain, but all are blacklisted or unreachable. |

**Feedback**

| Field | Type | Description |
|---|---|---|
| `frontiers_remaining` | `uint32` | Frontier clusters still open. |
| `explored_area_m2` | `float32` | Known-space area so far, in square meters. |
| `current_goal` | `geometry_msgs/Point` | Frontier goal currently being pursued, in the map frame. |

## Build

From the root of your ROS 2 workspace:

```bash
colcon build --packages-select dome_nav_msgs
source install/setup.bash
```

Check that the action is visible:

```bash
ros2 interface show dome_nav_msgs/action/ExploreArea
```

## Usage

```python
from dome_nav_msgs.action import ExploreArea

goal = ExploreArea.Goal()
goal.map_name = ""  # use the running session's map
```

Add the dependency to your package's `package.xml`:

```xml
<depend>dome_nav_msgs</depend>
```

## License

MIT
