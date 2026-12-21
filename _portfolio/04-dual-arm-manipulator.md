---
title: "Dual-Arm Mobile Manipulator"
excerpt: "Brought up a dual-arm mobile manipulator for pipeline leak detection, with both 6-DOF arms moving together and a matching simulation in Gazebo and RViz.<br/><img src='/images/portfolio/robiduo-thumb.jpg' width='60%'>"
collection: portfolio
---

<div style="display:flex;gap:8px;margin-bottom:1em;">
<video src="/images/portfolio/video/robiduo-gripper.mp4" poster="/images/portfolio/video/robiduo-gripper.jpg" autoplay muted loop playsinline style="width:33%;border-radius:4px;"></video>
<video src="/images/portfolio/video/robiduo-both-arms.mp4" poster="/images/portfolio/video/robiduo-both-arms.jpg" autoplay muted loop playsinline style="width:33%;border-radius:4px;"></video>
<video src="/images/portfolio/video/robiduo-turning.mp4" poster="/images/portfolio/video/robiduo-turning.jpg" autoplay muted loop playsinline style="width:33%;border-radius:4px;"></video>
</div>

Research at the Center for Infrastructure Renewal. The goal is a robot that patrols a pipeline and sweeps a gas sensor along it to find leaks.

### What I did
- Got both 6-DOF arms and their grippers moving at the same time, using joint and Cartesian moves (MoveJ, MoveL, MoveP) to sweep a gas sensor along a pipe.
- Built a model of the robot (URDF) so it runs in Gazebo and RViz, with the simulated arm following the real one.
- Set up a patrol path in Gazebo as the starting point for autonomous inspection.

### Tools
ROS Noetic, Gazebo, RViz, URDF, Python, RealMan arms

### Simulation
<video src="/images/portfolio/video/robiduo-rviz-tracking.mp4" poster="/images/portfolio/video/robiduo-rviz-tracking.jpg" autoplay muted loop playsinline style="width:100%;border-radius:4px;"></video>
*Moving the real arm by hand while the RViz model follows it.*

<video src="/images/portfolio/video/robiduo-gazebo-patrol.mp4" poster="/images/portfolio/video/robiduo-gazebo-patrol.jpg" autoplay muted loop playsinline style="width:100%;border-radius:4px;"></video>
*The robot model in Gazebo, with the patrol map in RViz (sped up 2x).*
