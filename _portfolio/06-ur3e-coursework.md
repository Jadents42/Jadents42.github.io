---
title: "UR3e Industrial Arm (Coursework)"
excerpt: "Programmed a UR3e arm to play tic-tac-toe over ROS 2, plus palletizing, stacking, and conveyor pick and place.<br/><img src='/images/portfolio/ur3e-card2.jpg' width='41.1%'>"
collection: portfolio
---

<div style="display:flex;gap:8px;justify-content:center;margin:1em 0;">
<video src="/images/portfolio/video/ur3e-sorting.mp4" poster="/images/portfolio/video/ur3e-sorting.jpg" autoplay muted loop playsinline style="width:31.5%;border-radius:4px;"></video>
<video src="/images/portfolio/video/ur3e-conveyor.mp4" poster="/images/portfolio/video/ur3e-conveyor.jpg" autoplay muted loop playsinline style="width:31.5%;border-radius:4px;"></video>
</div>
<p style="text-align:center;"><em>Drawing, stacking, and conveyor pick and place (sped up 8x).</em></p>

Lab work for MXET 400 (Robotic Manipulators), spring 2026, on a UR3e 6-DOF arm with a gripper, a conveyor belt, and sensors.

### Tic-tac-toe robot
Final project, team of three. The arm plays tic-tac-toe against a person, run from Python over ROS 2.

<img src="/images/portfolio/ur3e-stack.jpg" alt="UR3e holding a block next to the tic-tac-toe board and conveyor" width="50%" style="display:block;margin:0 auto 0.4em;border-radius:4px;">
<p style="text-align:center;"><em>The board is on the table behind the conveyor, and the color sensor is on the belt.</em></p>

- The arm picks up a block and sets it in front of a color sensor. Red, green, or blue means it's the robot's turn. Brown means it's yours.
- On its turn, the robot checks the board for a winning move or a block, then places the piece on that square.
- On your turn, the conveyor clears the block and you type in your square.
- It finished its game in the demo with no collisions or emergency stops.

<video src="/images/portfolio/video/ur3e-tictactoe.mp4" poster="/images/portfolio/video/ur3e-tictactoe.jpg" autoplay muted loop playsinline style="width:45%;border-radius:4px;display:block;margin:0 auto;"></video>
<p style="text-align:center;"><em>One robot turn: grab a block, read its color, and place it on the board (sped up 4x).</em></p>

### Drawing, conveyor, and stacking
First project, team of two, programmed on the UR teach pendant.

- Drew a truck with a marker using linear moves.
- Unloaded blocks from a pallet onto the conveyor. IR sensors ran the belt, so two blocks dropped off the end and every third one stopped for inspection.
- Unloaded a second row and stacked it three blocks high.

### ROS 2 and simulation
- Planned moves in MoveIt and ran them on the real arm from a laptop.
- Set up publishers, subscribers, and services, and ran a simulated conveyor in Gazebo that kept spawning blocks of different colors.

### Tools
UR3e, PolyScope, ROS 2 Humble, MoveIt, Gazebo, RViz, Python

