---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<style>
.archive p, .archive li { font-size: 0.88em; line-height: 1.5; }
.archive li p { font-size: 1em; }
.archive h2 { font-size: 1.2em; margin-top: 1.4em; }
</style>

<a href="/files/resume.pdf" class="btn btn--primary">Download Resume (PDF)</a>

## Education

**MS Mechanical Engineering (Thesis)**, Texas A&M University  
Starting Spring 2027, expected December 2028  
Thesis research in pipe inspection robots

**BS Mechatronics Engineering Technology**, Texas A&M University  
December 2026 · Minor in Embedded Systems

## Experience

**Student Technician**, Center for Infrastructure Renewal, Texas A&M  
July 2026 to present · PI: Dr. Chenglin Wu
- Designed and built a 4-inch [pipe inspection crawler](/portfolio/01-pipe-crawler/) with custom TPU treads, differential steering, and a splay mechanism that braces the treads against the pipe wall
- Ran all power and data over one 50 ft PoE Ethernet tether, with live video and control at full length
- Got a [dual-arm mobile manipulator](/portfolio/04-dual-arm-manipulator/) running for pipeline leak detection, with both arms, the grippers, and the base moving together, plus a model in Gazebo and RViz
- Picked out and ordered the equipment for the lab's soldering and 3D printing benches

**Undergraduate Researcher**, Controls and Mechatronics Research Lab, Texas A&M  
May 2026 to present · PI: Dr. Xingyong Song
- Rebuilt a [modular package delivery mechanism](/portfolio/05-delivery-mechanism/) for an autonomous vehicle, coordinating 8 leadscrew actuators and 4 servos so it resizes, stacks, and delivers boxes without a gantry

## Projects

**[NASA VITAL Coastal Buoy Sensor Core](/portfolio/02-nasa-vital-capstone/)** · Capstone, 1st Place ESET at VPS  
Sensors lead on a $1.2M NASA funded platform. Got the sensors, CANopen bus, and LoRaWAN working, set up the test bench, and debugged both custom boards.

**[Custom 3-DOF Robot Arm](/portfolio/03-3dof-robot-arm/)**  
Built from scratch. Derived the kinematics with Product of Exponentials, solved IK to within 1 mm, and drew shapes with cubic spline paths.

**[UR3e Industrial Arm](/portfolio/06-ur3e-coursework/)** · Coursework  
Programmed a UR3e with a team to play tic-tac-toe against a person over ROS 2, using a color sensor and a conveyor.

**[SCUTTLE Golf Ball Collector](/portfolio/07-scuttle-coursework/)** · Coursework  
Built the vision side of a robot that finds golf balls by color, collects them, and avoids obstacles with LiDAR.

## Skills

**Programming:** Python, C, C++, ARM Assembly  
**Robotics & Controls:** ROS1, ROS2, Gazebo, RViz, URDF, SLAM, kinematics, screw theory, motion planning, trajectory generation, PID, OpenCV, YOLOv8  
**Design & Fabrication:** mechanism design, Fusion 360, SolidWorks, Onshape, KiCad, PCB bring-up and debugging, 3D printing  
**Embedded:** STM32, ESP32, RP2040, Raspberry Pi, FreeRTOS, CAN/CANopen, LoRaWAN, PoE, I2C, SPI, UART, oscilloscope, soldering
