---
title: "SCUTTLE Golf Ball Collector (Coursework)"
excerpt: "A SCUTTLE robot that roams, spots golf balls of a chosen color with its camera, and drives over them to collect them while avoiding obstacles with LiDAR.<br/><img src='/images/portfolio/scuttle-card4.jpg' width='60%'>"
collection: portfolio
---

<img src="/images/portfolio/scuttle-side.jpg" alt="SCUTTLE with camera and LiDAR" width="70%" style="display:block;margin:0 auto 1em;">
<video src="/images/portfolio/video/scuttle-capture.mp4" poster="/images/portfolio/video/scuttle-capture.jpg" autoplay muted loop playsinline style="width:35%;display:block;margin:0 auto 1em;border-radius:4px;"></video>

MXET 300 final project, spring 2025, team of three. Pick a ball color, and the robot uses its camera to find those golf balls, drives over them, and catches them in a corral under the chassis, while LiDAR keeps it from running into anything.

<div style="display:flex;gap:8px;justify-content:center;margin:1em 0;">
<div style="width:32%;text-align:center;font-size:0.85em;"><iframe src="https://www.youtube.com/embed/_zA_ZooSei0?autoplay=1&mute=1&loop=1&playlist=_zA_ZooSei0&controls=0&modestbranding=1&playsinline=1" allow="autoplay" style="width:100%;aspect-ratio:9/16;border:0;border-radius:4px;" allowfullscreen></iframe><br><em>Green ball run</em></div>
<div style="width:32%;text-align:center;font-size:0.85em;"><iframe src="https://www.youtube.com/embed/TYcYg46tQR0?autoplay=1&mute=1&loop=1&playlist=TYcYg46tQR0&controls=0&modestbranding=1&playsinline=1" allow="autoplay" style="width:100%;aspect-ratio:9/16;border:0;border-radius:4px;" allowfullscreen></iframe><br><em>Red ball run</em></div>
</div>

### How it works
- **Roam:** circles slowly, scanning for balls and obstacles.
- **Track:** spots a ball with the camera and drives over it.
- **Avoid:** LiDAR sees something ahead, the robot backs off and turns away. Overrides everything else.

<div style="display:flex;gap:8px;justify-content:center;margin:1em 0;">
<div style="width:32%;text-align:center;font-size:0.85em;"><iframe src="https://www.youtube.com/embed/VQ_0ICbLJsg?autoplay=1&mute=1&loop=1&playlist=VQ_0ICbLJsg&controls=0&modestbranding=1&playsinline=1" allow="autoplay" style="width:100%;aspect-ratio:9/16;border:0;border-radius:4px;" allowfullscreen></iframe><br><em>First ball capture</em></div>
<div style="width:32%;text-align:center;font-size:0.85em;"><iframe src="https://www.youtube.com/embed/N7wYSPgyTos?autoplay=1&mute=1&loop=1&playlist=N7wYSPgyTos&controls=0&modestbranding=1&playsinline=1" allow="autoplay" style="width:100%;aspect-ratio:9/16;border:0;border-radius:4px;" allowfullscreen></iframe><br><em>Early obstacle avoidance</em></div>
</div>

### What I did
- Built out the vision side: HSV filtering, field of view, target width, and angle margin, so the robot locks onto the right ball and lines up on it.
- Worked on the obstacle detection logic, target detection logic, and PID tuning.

### Results
- Picks up a ball, dodges an obstacle, and grabs the next one in a single run
- Collects any ball color you set at startup: orange, green, or red

<div style="display:flex;gap:8px;justify-content:center;margin:1em 0;">
<div style="width:32%;text-align:center;font-size:0.85em;"><iframe src="https://www.youtube.com/embed/4lgOXVAmsAQ?autoplay=1&mute=1&loop=1&playlist=4lgOXVAmsAQ&controls=0&modestbranding=1&playsinline=1" allow="autoplay" style="width:100%;aspect-ratio:9/16;border:0;border-radius:4px;" allowfullscreen></iframe><br><em>Back-to-back pickups</em></div>
</div>

### Tools
Python, Raspberry Pi, OpenCV, Logitech C922, SICK TiM561 LiDAR, PID control
