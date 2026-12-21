---
title: "4-Inch Pipe Inspection Crawler"
excerpt: "A tracked crawler I designed and built to inspect the inside of 4-inch pipes. Power, video, and control all run over one 50 ft Ethernet cable.<br/><img src='/images/portfolio/crawler-card.jpg' width='48%'>"
collection: portfolio
---

<video src="/images/portfolio/video/crawler-pipe.mp4" poster="/images/portfolio/video/crawler-pipe.jpg" autoplay muted loop playsinline style="width:100%;margin-bottom:1em;border-radius:4px;"></video>

Inspecting a small pipe from the inside usually means an expensive commercial crawler. I designed and built one that fits a 4-inch pipe for about $284 in parts.

### What I did
- Designed the chassis, a custom sprocket and TPU tread profile, and a 0 to 45 degree splay mechanism that presses the treads against the pipe wall. The splay fixed a traction problem from the first pipe test.
- Ran all power and data over a single 50 ft PoE Ethernet tether. A Radxa Zero 3E with a PoE HAT powers the robot, provides the 12V motor rail, and streams live video back to a laptop.
- Wired the drive electronics (RP2040 for encoder processing, TB6612FNG motor driver) and put together the full bill of materials.

### Results
- Drives the full 50 ft tether length inside the pipe with live video and remote control
- About $284 in parts to reproduce
- Being written up as a journal paper with my PI

**Next:** a version 2 with a low-light camera and a laser profiler to measure the pipe wall.

### Tools
Radxa Zero 3E, RP2040, PoE, CAD, 3D printing (PLA+, PETG, TPU)

<div style="display:flex;gap:8px;">
<video src="/images/portfolio/video/crawler-steering.mp4" poster="/images/portfolio/video/crawler-steering.jpg" autoplay muted loop playsinline style="flex:1.78;min-width:0;border-radius:4px;"></video>
<video src="/images/portfolio/video/crawler-camera.mp4" poster="/images/portfolio/video/crawler-camera.jpg" autoplay muted loop playsinline style="flex:0.94;min-width:0;border-radius:4px;"></video>
</div>
*Left: differential steering on the floor. Right: the live camera feed from inside a dark pipe.*

<img src="/images/portfolio/crawler-splay.jpg" alt="Front view of the crawler with the treads splayed out" width="54%" style="display:block;margin:0 auto;">

Because the treads splay out to meet the wall, the same crawler drives on flat ground and works across a range of pipe sizes, not just one diameter.

<video src="/images/portfolio/video/field-6484.mp4" poster="/images/portfolio/video/field-6484.jpg" autoplay muted loop playsinline style="width:33%;display:block;margin:0 auto 0.5em;border-radius:4px;"></video>
<p style="text-align:center;"><em>My crawler on a live test in steel pipe.</em></p>

### Testing the University of Michigan crawler
Our lab also works with the University of Michigan, who built their own pipe crawler. Theirs is made only for 4-inch pipe, but it is better at climbing vertical runs and taking turns. Testing and debugging it taught me a lot about how to design these robots.

<div style="display:flex;gap:8px;">
<video src="/images/portfolio/video/field-3146.mp4" poster="/images/portfolio/video/field-3146.jpg" autoplay muted loop playsinline style="width:50%;border-radius:4px;"></video>
<video src="/images/portfolio/video/field-3149.mp4" poster="/images/portfolio/video/field-3149.jpg" autoplay muted loop playsinline style="width:30.6%;border-radius:4px;"></video>
</div>
