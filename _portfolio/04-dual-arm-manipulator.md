---
title: "Dual-Arm Mobile Manipulator"
excerpt: "Programmed a dual-arm mobile manipulator for leak detection, with both 6-DOF arms moving together and a matching simulation in Gazebo and RViz.<br/><img src='/images/portfolio/robiduo-card2.jpg' width='35.1%'>"
collection: portfolio
---

<div style="display:flex;gap:8px;margin-bottom:1em;">
<video src="/images/portfolio/video/robiduo-gripper.mp4" poster="/images/portfolio/video/robiduo-gripper.jpg" autoplay muted loop playsinline style="width:33%;border-radius:4px;"></video>
<video src="/images/portfolio/video/robiduo-both-arms.mp4" poster="/images/portfolio/video/robiduo-both-arms.jpg" autoplay muted loop playsinline style="width:33%;border-radius:4px;"></video>
<video src="/images/portfolio/video/robiduo-turning.mp4" poster="/images/portfolio/video/robiduo-turning.jpg" autoplay muted loop playsinline style="width:33%;border-radius:4px;"></video>
</div>

I programmed this dual-arm mobile manipulator at the Center for Infrastructure Renewal for pipeline leak detection.

### What I did
- Got both 6-DOF arms, the grippers, and the base moving together, using joint and Cartesian moves (MoveJ, MoveL, MoveP). The vendor setup only controlled one arm at a time.
- Built the full robot model (URDF) almost from scratch, since the manufacturer only gave us the individual arms. A labmate did the CAD for the body, and I put it all together: mounting the arms, adding the grippers, and getting it running in RViz and Gazebo. The RViz model follows the real robot live.
- Set up a patrol path in Gazebo as the starting point for autonomous inspection.

This project is on hold so I can focus on the pipe crawler. Leaks are rare, so a crawler that inspects the inside of the pipe is the more practical tool.

### Tools
ROS Noetic, Gazebo, RViz, URDF, Python, RealMan arms

### Simulation
<video src="/images/portfolio/video/robiduo-rviz-tracking.mp4" poster="/images/portfolio/video/robiduo-rviz-tracking.jpg" autoplay muted loop playsinline style="width:85%;display:block;margin:0 auto;border-radius:4px;"></video>
*Moving the real arm by hand while the RViz model follows it.*

<video src="/images/portfolio/video/robiduo-gazebo-patrol.mp4" poster="/images/portfolio/video/robiduo-gazebo-patrol.jpg" autoplay muted loop playsinline style="width:85%;display:block;margin:0 auto;border-radius:4px;"></video>
*The robot model in Gazebo, with the patrol map in RViz (sped up 2x).*
