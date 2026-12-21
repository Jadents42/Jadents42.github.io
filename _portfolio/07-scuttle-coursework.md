---
title: "SCUTTLE Golf Ball Collector (Coursework)"
excerpt: "A SCUTTLE robot that roams, spots golf balls of a chosen color with its camera, and drives over them to collect them while avoiding obstacles with LiDAR.<br/><img src='/images/portfolio/scuttle-balls-card.jpg' width='60%'>"
collection: portfolio
---

<div style="display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin-bottom:1em;">
<div style="width:calc(33% - 6px);text-align:center;font-size:0.85em;"><iframe src="https://www.youtube.com/embed/_zA_ZooSei0?autoplay=1&mute=1&loop=1&playlist=_zA_ZooSei0&controls=0&modestbranding=1&playsinline=1" allow="autoplay" style="width:100%;aspect-ratio:9/16;border:0;border-radius:4px;" allowfullscreen></iframe><br><em>Green ball run</em></div>
<div style="width:calc(33% - 6px);text-align:center;font-size:0.85em;"><iframe src="https://www.youtube.com/embed/TYcYg46tQR0?autoplay=1&mute=1&loop=1&playlist=TYcYg46tQR0&controls=0&modestbranding=1&playsinline=1" allow="autoplay" style="width:100%;aspect-ratio:9/16;border:0;border-radius:4px;" allowfullscreen></iframe><br><em>Red ball run</em></div>
<div style="width:calc(33% - 6px);text-align:center;font-size:0.85em;"><iframe src="https://www.youtube.com/embed/VQ_0ICbLJsg?autoplay=1&mute=1&loop=1&playlist=VQ_0ICbLJsg&controls=0&modestbranding=1&playsinline=1" allow="autoplay" style="width:100%;aspect-ratio:9/16;border:0;border-radius:4px;" allowfullscreen></iframe><br><em>First ball capture</em></div>
<div style="width:calc(33% - 6px);text-align:center;font-size:0.85em;"><iframe src="https://www.youtube.com/embed/N7wYSPgyTos?autoplay=1&mute=1&loop=1&playlist=N7wYSPgyTos&controls=0&modestbranding=1&playsinline=1" allow="autoplay" style="width:100%;aspect-ratio:9/16;border:0;border-radius:4px;" allowfullscreen></iframe><br><em>Early obstacle avoidance</em></div>
<div style="width:calc(33% - 6px);text-align:center;font-size:0.85em;"><iframe src="https://www.youtube.com/embed/4lgOXVAmsAQ?autoplay=1&mute=1&loop=1&playlist=4lgOXVAmsAQ&controls=0&modestbranding=1&playsinline=1" allow="autoplay" style="width:100%;aspect-ratio:9/16;border:0;border-radius:4px;" allowfullscreen></iframe><br><em>Testing the limits</em></div>
</div>

Final project for MXET 300 (Mechatronics I), spring 2025, with a team of three. You tell the robot what color golf ball to look for, and it finds those balls and drives over them, catching them in a 3D printed corral that hangs under the chassis.

### How it works
The robot runs three behaviors, from lowest to highest priority:
- **Roaming:** drives in a slow circle, scanning for balls and obstacles.
- **Tracking:** when the camera spots a ball of the chosen color, it drives straight at it until the ball fills the frame, which means it has driven over it and caught it. Then it goes back to roaming.
- **Obstacle avoidance:** if the LiDAR sees something within a 60 degree cone in front of it, the robot backs up and turns away, overriding everything else. It backs up faster the closer the obstacle is.

### What I did
- Wrote the camera side: an HSV color filter that picks out the chosen ball color and finds the ball in the frame.
- Wrote the LiDAR obstacle detection, which picks out the nearest object, ignores anything behind the robot, and decides when something is close enough to avoid.
- Tuned the HSV ranges, field of view, target width, and angle margin alongside the PID gains to cut down on overshoot and drifting.

### Results
- Avoided multiple obstacles and collected multiple balls in a single run
- Could be set to collect any one ball color at startup

### Tools
Python, Raspberry Pi, OpenCV, SICK LiDAR, PID control
