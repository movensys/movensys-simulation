# Bi-manual Indy7 Cell (`indy7_bimanual`)

Two Neuromeka Indy7 v3 arms mounted sideways on a column above a table, each
with a two-finger gripper whose linkage moves, as one robot with 36 joints. The scenes connect
to the `indy7_bimanual` model of
[`movensys-manipulator`](https://github.com/movensys/movensys-manipulator), so
MoveIt 2 can plan and execute for the left arm, the right arm or both together,
and a service call opens or closes each gripper.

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
6. Close and open a gripper. `true` closes and `false` opens. Use
   `/wmx/left_arm/set_gripper` for the left arm.
   ```
   mros ros2 service call /wmx/right_arm/set_gripper std_srvs/srv/SetBool '"{data: true}"'
   mros ros2 service call /wmx/right_arm/set_gripper std_srvs/srv/SetBool '"{data: false}"'
   ```
   Call it when the arm has stopped, about a second after a motion is reported
   as finished. See [Physics](#physics).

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
| `/joint_states`  | `sensor_msgs/JointState` | published  | All 36 joints, stamped with simulation time          |
| `/joint_command` | `sensor_msgs/JointState` | subscribed | Position targets, and velocity targets if given      |

- The arm joints are `left_arm_joint0` … `left_arm_joint5` and `right_arm_joint0` …
  `right_arm_joint5`, in radians.
- `left_arm_picker_1_joint` and `right_arm_picker_1_joint` drive the grippers.
  A value is the angle, in radians, of the bars that carry the fingers: 0 is
  open, with 95 mm between the pads, and 0.9441 is closed. Pads `w` mm apart
  need `0.7908 - asin((w - 16.8) / 110)`.
- Each gripper has eleven more joints, `<arm>_picker_2_joint` and
  `<arm>_picker_<1|2>_<finger|outer_link|rocker|coupler|push_rod>_joint`. They
  always follow `picker_1_joint` of their gripper, so a target for one of them
  does nothing.
- A command is applied by joint name and may name any of the joints. Joints it
  does not name keep their targets. Each bridge names the six joints of its arm
  and `picker_1_joint` and `picker_2_joint` of its gripper.
- Isaac Sim publishes positions rounded to four decimals, which is 0.1 mrad.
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

In the `ready` pose each gripper points straight down, with its grasp point,
where the pads meet when the gripper closes, 0.25 m above the table at
(±0.25, −0.15). The left
gripper is then above the crate and the right one above the tray, and the
fingers move along X.

## Physics

- PhysX runs at 240 steps per second on the CPU. The scenes set this themselves.
- The robot is one fixed-base articulation. Its joints are position controlled,
  with the angle, speed and torque limits of the URDF.
- The arm links and the grippers collide with the table, the emergency-stop
  buttons, the floor, the objects and the other arm with its gripper. They do
  not collide with their own arm and gripper or with the column. MoveIt's
  planning keeps the arms clear of those.
- Each arm link collides as the convex hull of its collision mesh, so contact can
  start a little before the drawn surfaces meet. A gripper collides as a hull of
  its housing and, on each side, hulls of the two bars that carry the finger, of
  the coupler and of the finger block, and a box for the pad.
- A gripper closes or opens in just under a second, and a closing gripper stops
  at what it meets and holds it. One drive moves the whole linkage of a
  gripper.
- Each finger hangs on two parallel bars and keeps its direction while it
  swings inwards. The pads move on an arc: when they meet they are 15.7 mm
  further from the flange than when the gripper is open.
- Each finger presses with 45 N on anything up to 40 mm wide. That is the
  lowest setting of the DH-Robotics AG-160-95 the gripper is modelled on. The
  drive's torque is limited, so wider things are held harder: 49 N at 60 mm and
  up to 64 N near the full opening.
- Rocker, coupler and push rod turn in fixed proportion to the bars that carry
  the finger. In the real linkage the proportions change a little on the way,
  so the pin the three share is drawn up to 0.6 mm from the rocker's bore.
- The pads are rubber: friction 1.0 static and 0.8 dynamic, and contact that
  gives, so a pad sinks about 0.6 mm into the cap of a bottle. A held bottle
  stays in place up to a pull of about 18 N. It can shift by some 0.15 mm
  between the pads while it is held, and opening the gripper can move a bottle
  that stands on the table by up to about 1 mm.
- A resting arm hangs up to 0.033° below where it was sent, 0.3 mm at the
  gripper in `ready`. When a gripper service is called, `sim_bridge` tells the
  arm to stay where `/joint_states` reports it. So the arm sinks by that much
  again with each call until the next motion, and an arm that is still arriving
  stops short. In a test at half speed an arm was about 10 mrad behind when the
  motion was reported as finished, and at rest a second later.
- Bottles and the carton, whose flaps are hinged, are free bodies. The crate and
  the tray are fixed to the table.

## Not Included Yet

- Opening a gripper part of the way. The service opens or closes it completely,
  and an open gripper is too wide to come down around one bottle in the full
  crate, where the caps are 16 mm apart and a pad is 12 mm thick.
  `/joint_command` itself takes any angle for `picker_1_joint`.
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
generated from `movensys-manipulator` commit `801408e` with the moving gripper
linkage on top of it, which was not committed at the time.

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

The gripper geometry is converted from the gripper mesh of the Dobot CR3A model
in `movensys-manipulator`
(`movensys_manipulator_description/urdf/dobot_cr3a/assets/gripper.STL`), split
into a housing, two fingers and the bars of the linkage. No source or licence is recorded for that mesh.
The same README describes the split.
