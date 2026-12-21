---
title: "Dual-Arm Mobile Manipulator"
excerpt: "Brought up a dual-arm mobile manipulator for pipeline leak detection, with both 6-DOF arms moving together and a matching simulation in Gazebo and RViz.<br/><img src='/images/portfolio/robiduo-thumb.jpg' width='60%'>"
collection: portfolio
---

<!-- TODO: add YouTube video ID, then remove these comment markers
<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;margin-bottom:1em;">
<iframe src="https://www.youtube.com/embed/ROBIDUO_VIDEO_ID" style="position:absolute;top:0;left:0;width:100%;height:100%;" frameborder="0" allowfullscreen></iframe>
</div>
-->

Research at the Center for Infrastructure Renewal. The goal is a robot that patrols a pipeline and sweeps a gas sensor along it to find leaks.

### What I did
- Got both 6-DOF arms and their grippers moving at the same time, using joint and Cartesian moves (MoveJ, MoveL, MoveP) to sweep a gas sensor along a pipe.
- Built a model of the robot (URDF) so it runs in Gazebo and RViz, with the simulated arm following the real one.
- Set up a patrol path in Gazebo as the starting point for autonomous inspection.

### Tools
ROS Noetic, Gazebo, RViz, URDF, Python, RealMan arms

<!-- TODO: add YouTube video ID, then remove these comment markers
<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;margin-bottom:1em;">
<iframe src="https://www.youtube.com/embed/RVIZ_GAZEBO_VIDEO_ID" style="position:absolute;top:0;left:0;width:100%;height:100%;" frameborder="0" allowfullscreen></iframe>
</div>
-->
