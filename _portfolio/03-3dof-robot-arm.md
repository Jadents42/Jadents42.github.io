---
title: "3-DOF Robot Arm"
excerpt: "A 3-DOF arm I built and programmed from scratch, with hand-derived kinematics and cubic spline paths. It draws shapes on paper.<br/><img src='/images/portfolio/arm-card7.jpg' width='32.4%'>"
collection: portfolio
---

<video src="/images/portfolio/video/arm-drawing.mp4" poster="/images/portfolio/video/arm-drawing.jpg" autoplay muted loop playsinline style="width:32%;display:block;margin:0 auto 0.5em;border-radius:4px;"></video>
<p style="text-align:center;"><em>The arm drawing shapes on paper (sped up 4x).</em></p>

Final project for MXET 345 (Numerical Methods). The arm runs on math I derived by hand: screw theory for the kinematics, a Newton-Raphson solver for the joint angles, and cubic splines for the path. I used it to draw shapes on paper, like a star and a smiley face.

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

### More clips
<div style="display:flex;gap:8px;justify-content:center;">
<video src="/images/portfolio/video/arm-joints.mp4" poster="/images/portfolio/video/arm-joints.jpg" autoplay muted loop playsinline style="width:31.25%;border-radius:4px;"></video>
<video src="/images/portfolio/video/arm-ovals.mp4" poster="/images/portfolio/video/arm-ovals.jpg" autoplay muted loop playsinline style="width:31.25%;border-radius:4px;"></video>
</div>
<p style="text-align:center;"><em>Left: a close-up of the joints moving. Right: testing the oval paths (sped up 2x).</em></p>

### Tools
Python, screw theory, Newton-Raphson IK, cubic splines, servos, Pololu Maestro
