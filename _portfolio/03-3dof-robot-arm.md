---
title: "3-DOF Robot Arm"
excerpt: "A 3-DOF arm I built and programmed from scratch, with hand-derived kinematics and smooth spline paths. It draws shapes on paper."
# TODO thumbnail: /images/portfolio/arm-thumb.jpg
collection: portfolio
---

<!-- TODO: add YouTube video ID, then remove these comment markers
<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;margin-bottom:1em;">
<iframe src="https://www.youtube.com/embed/ARM_VIDEO_ID" style="position:absolute;top:0;left:0;width:100%;height:100%;" frameborder="0" allowfullscreen></iframe>
</div>
-->

Final project for MXET 345 (Numerical Methods). The goal was to control the arm with math instead of raw position commands.

### What I did
- Built the arm, including the mechanical design, power electronics, and embedded control.
- Derived the forward kinematics with screw theory and the Product of Exponentials. Solved inverse kinematics with a Jacobian based Newton-Raphson solver, with a 0.1 rad per step clamp to keep it stable near singularities.
- Replaced the servo controller's built in speed limiting with my own exponential moving average filter, which removed the jerky starts, stops, and overshoot.
- Wrote cubic spline paths with smooth velocity at each waypoint, timed by path length so the pen moves at a set speed.

### Results
- IK converged to within 1 mm in under 50 iterations for every waypoint
- Drew six shapes on paper: rough and smooth ovals, a smiley face, a frown, a star, and a square
- The rough and smooth ovals below show what the filtering and splines changed

<!-- TODO: add image, then remove these comment markers
<img src="/images/portfolio/arm-rough-vs-smooth.jpg" alt="Rough oval vs smooth spline oval" width="100%">
-->

### Tools
Python, screw theory, Newton-Raphson IK, cubic splines, servos, Pololu Maestro
