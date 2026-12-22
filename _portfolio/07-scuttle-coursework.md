---
title: "SCUTTLE Golf Ball Collector (Coursework)"
excerpt: "A SCUTTLE robot that roams, spots golf balls of a chosen color with its camera, and drives over them to collect them while avoiding obstacles with LiDAR.<br/><img src='/images/portfolio/scuttle-card4.jpg' width='48%'>"
collection: portfolio
---

<video src="/images/portfolio/video/scuttle-capture.mp4" poster="/images/portfolio/video/scuttle-capture.jpg" autoplay muted loop playsinline style="width:33.25%;display:block;margin:0 auto 1em;border-radius:4px;"></video>

MXET 300 final project, spring 2025, team of three. Select a ball color, and the robot uses its camera to find those golf balls, drives over them, and catches them in a corral under the chassis, while LiDAR keeps it from running into anything.

<div style="display:flex;gap:8px;justify-content:center;margin:1em 0;">
<div style="width:28.8%;text-align:center;font-size:0.85em;"><video src="/images/portfolio/video/scuttle-green.mp4" poster="/images/portfolio/video/scuttle-green.jpg" autoplay muted loop playsinline style="width:100%;border-radius:4px;"></video><br><em>Green ball run</em></div>
<div style="width:28.8%;text-align:center;font-size:0.85em;"><video src="/images/portfolio/video/scuttle-red.mp4" poster="/images/portfolio/video/scuttle-red.jpg" autoplay muted loop playsinline style="width:100%;border-radius:4px;"></video><br><em>Red ball run</em></div>
</div>

### How it works
- **Roam:** circles slowly, scanning for balls and obstacles.
- **Track:** spots a ball with the camera and drives over it.
- **Avoid:** LiDAR sees something ahead, the robot backs off and turns away. Overrides everything else.

<div style="display:flex;gap:8px;justify-content:center;margin:1em 0;">
<div style="width:28.8%;text-align:center;font-size:0.85em;"><video src="/images/portfolio/video/scuttle-first.mp4" poster="/images/portfolio/video/scuttle-first.jpg" autoplay muted loop playsinline style="width:100%;border-radius:4px;"></video><br><em>First ball capture</em></div>
<div style="width:28.8%;text-align:center;font-size:0.85em;"><video src="/images/portfolio/video/scuttle-avoid.mp4" poster="/images/portfolio/video/scuttle-avoid.jpg" autoplay muted loop playsinline style="width:100%;border-radius:4px;"></video><br><em>Early obstacle avoidance (2x)</em></div>
</div>

### What I did
- Built out the vision side: HSV filtering, field of view, target width, and angle margin, so the robot locks onto the right ball and lines up on it.
- Worked on the obstacle detection logic, target detection logic, and PID tuning.

<div style="display:flex;gap:8px;justify-content:center;align-items:flex-start;margin:1em 0 0.4em;">
<img src="/images/portfolio/scuttle-hsv-orange.png" alt="HSV filter tuned so only the orange ball shows" style="width:49%;border-radius:4px;">
<img src="/images/portfolio/scuttle-hsv-green.png" alt="HSV filter tuned so only the green ball shows" style="width:49%;border-radius:4px;">
</div>
<p style="text-align:center;font-size:0.85em;"><em>Tuning the HSV filter so the camera only sees one ball color.</em></p>

### Results
- Picks up a ball, dodges an obstacle, and grabs the next one in a single run
- Collects any ball color you set at startup: orange, green, or red

<div style="display:flex;gap:8px;justify-content:center;margin:1em 0;">
<div style="width:28.8%;text-align:center;font-size:0.85em;"><video src="/images/portfolio/video/scuttle-double.mp4" poster="/images/portfolio/video/scuttle-double.jpg" autoplay muted loop playsinline style="width:100%;border-radius:4px;"></video><br><em>Back-to-back pickups (2x)</em></div>
</div>

### Tools
Python, Raspberry Pi, OpenCV, Logitech C922, SICK TiM561 LiDAR, PID control
