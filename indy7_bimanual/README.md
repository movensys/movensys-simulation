# Bi-manual Indy7 Cell (`indy7_bimanual`)

Two Neuromeka Indy7 v3 arms mounted sideways on a column above a table, as one
robot with twelve joints. The scenes connect to the `indy7_bimanual` model of
[`movensys-manipulator`](https://github.com/movensys/movensys-manipulator), so
MoveIt 2 can plan and execute for the left arm, the right arm or both together.

These scenes are simulation only. There are no HIL or real-robot variants.

## Scenes

| Scene                           | Contents                                                              |
|---------------------------------|-----------------------------------------------------------------------|
| `trajectory_simulation.usd`     | The cell and the robot                                                |
| `bottle_packing_simulation.usd` | The same, plus a crate of 40 bottles, a tray, a carton and one loose bottle |

## Requirements

- Isaac Sim 6.2. The scenes were built and tested with 6.2.0-rc.14 and have not
  been tried on earlier versions.
- ROS 2 Jazzy and the environment variables from the
  [Quick Start](../README.md#quick-start). The scenes take the ROS domain from
  `ROS_DOMAIN_ID`.
- `movensys-manipulator` with the `indy7_bimanual` model, built in its container.

## Running a Scene

1. Start Isaac Sim 6.2 from a shell with the ROS 2 environment set. Its full app
   loads the ROS 2 bridge itself.
2. Open `~/workspaces/movensys-simulation/indy7_bimanual/bottle_packing_simulation.usd`
   (or `trajectory_simulation.usd`) and press **Play**.
3. Start the simulator bridge. It starts one bridge per arm.
   ```
   mros env MANIPULATOR_MODEL=indy7_bimanual ros2 launch movensys_manipulator_moveit_config sim_bridge.launch.py use_sim_time:=true
   ```
4. Start MoveIt 2.
   ```
   mros env MANIPULATOR_MODEL=indy7_bimanual ros2 launch movensys_manipulator_moveit_config moveit.launch.py use_sim_time:=true
   ```
5. In RViz, choose the planning group `left_arm`, `right_arm` or `both_arms`,
   pick the goal state `ready` and press **Plan & Execute**. Zoom out first:
   the saved view is set for a smaller robot.

Do not pass `loopback:=true` to the bridge. That option replaces the simulator.

Keep the simulation at real time. The bridge sends each trajectory by the wall
clock and does not wait for the simulator. In a test without a window on a
workstation with an RTX 5090, the packing scene ran at 59 to 60 frames per
second, 0.99 times real time.

## ROS 2 Interface

Both scenes carry the same two action graphs, `/Graph/ROS_Clock` and
`/Graph/ROS_JointStates`.

| Topic            | Type                     | Direction  | Content                                              |
|------------------|--------------------------|------------|------------------------------------------------------|
| `/clock`         | `rosgraph_msgs/Clock`    | published  | Simulation time, once per frame                      |
| `/joint_states`  | `sensor_msgs/JointState` | published  | All twelve joints, stamped with simulation time      |
| `/joint_command` | `sensor_msgs/JointState` | subscribed | Position targets, and velocity targets if given      |

- Joint names are `left_arm_joint0` … `left_arm_joint5` and `right_arm_joint0` …
  `right_arm_joint5`.
- A command is applied by joint name and may name any of the joints. Joints it
  does not name keep their targets. Each bridge names the six joints of its arm.
- The scene takes one command message per frame, in the order they arrive, and
  keeps up to ten waiting. Two arms sending waypoints a few frames apart fit
  easily. A stream of more than 60 messages per second would fall behind.
- Simulation time keeps counting across **Stop** and **Play**. After **Stop**
  the arms return to the zero pose and wait for a new command.

## Layout

The scene origin is the `world_manipulator` frame of the ROS model: the centre of
the cell base on the floor, Z up. The cell faces −Y, the left arm is the one at
+X, and the table top is at z = 0.8 m.

| Object                  | Prim                                   | Position on the table (x, y) | Size (m)               |
|-------------------------|----------------------------------------|------------------------------|------------------------|
| Crate                   | `/World/Crate`                         | (0.26, −0.14)                | 0.208 × 0.328 × 0.045  |
| Bottles in the crate    | `/World/Bottles/bottle_00` … `bottle_39` | 5 × 8 grid, 0.04 m apart    | ⌀ 0.032 × 0.080        |
| Loose bottle            | `/World/Bottles/bottle_40`             | (−0.08, −0.05)               | ⌀ 0.032 × 0.080        |
| Tray                    | `/World/Tray`                          | (−0.26, −0.20)               | 0.206 × 0.136 × 0.040  |
| Carton, flaps open      | `/World/Carton`                        | (0.00, −0.22)                | 0.048 × 0.045 × 0.159  |

The robot is at `/World/movensys_manipulator`. `/World/Cell` is the CAD of the
cell and is only drawn. `/World/CellColliders` holds the boxes that stand in for
the table and the two emergency-stop buttons in the physics.

In the `ready` pose each tool flange is 0.25 m above the table and points
straight down. The left flange is then above the crate and the right one above
the tray.

## Physics

- PhysX runs at 240 steps per second on the CPU. The scenes set this themselves.
- The robot is one fixed-base articulation. Its joints are position controlled,
  with the angle, speed and torque limits of the URDF.
- The arm links collide with the table, the emergency-stop buttons, the floor,
  the objects and the links of the other arm. They do not collide with the links
  of their own arm or with the column. MoveIt's planning keeps the arms clear of
  those.
- Each arm link collides as the convex hull of its collision mesh, so contact can
  start a little before the drawn surfaces meet. The hull of the last link
  reaches 7 mm past the flange face.
- Bottles and the carton, whose flaps are hinged, are free bodies. The crate and
  the tray are fixed to the table.

## Not Included Yet

- Grippers or tools. Each arm ends at its bare flange.
- Cameras, and topics for the poses of the objects.
- A packing task. The scenes provide the cell; nothing moves the bottles yet.

## Folder Layout

```
indy7_bimanual/
├── trajectory_simulation.usd
├── bottle_packing_simulation.usd
├── movensys_manipulator/   # the robot, and cell_colliders.usda
├── cell/                   # CAD of the cell, drawn only
└── bottle_packing/         # bottle, crate, tray and carton
```

The scenes refer only to files in this folder, so it can be moved as a whole.

Everything here except this file is generated. The generator is
`bi-manipulation-support/scripts/` in the `isaac-sim-assets` repository:
`build_robot.py` imports the robot from the xacro of `movensys-manipulator`,
`build_ros_scene.py` writes this folder and `check_ros_scene.py` tests a scene.
Change the generator and run it again, not the files here. This version was
generated from `movensys-manipulator` commit `86cd3d7`.

Unlike the Dobot folders, the robot asset has the layout of the Isaac Sim 6.2
URDF importer: `movensys_manipulator.usda` with a `payloads/` folder and a
`Physics` variant set. The scenes select the `physx` variant.

## Third-Party Content

The arm geometry in `movensys_manipulator/payloads/geometries.usd` is converted
from the Indy7 v3 meshes of Neuromeka's
[`indy-ros2`](https://github.com/neuromeka-robotics/indy-ros2) repository
(`indy_description/meshes/indy7_v3/`, commit
`ca0353f077620c877c1edff2e26c8cd976773f27`), which its `package.xml` declares as
BSD-3-Clause. The visual meshes were reduced in triangle count on the way; see
`movensys_manipulator_description/urdf/indy7_bimanual/assets/README.md` in
`movensys-manipulator`.
