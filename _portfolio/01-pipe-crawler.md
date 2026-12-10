---
title: "4-Inch Pipe Inspection Crawler"
excerpt: "A tracked crawler I designed and built to inspect the inside of 4-inch pipes. Power, video, and control all run over one 50 ft Ethernet cable."
# TODO thumbnail: /images/portfolio/crawler-thumb.jpg
collection: portfolio
---

<!-- TODO: add YouTube video ID, then remove these comment markers
<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;margin-bottom:1em;">
<iframe src="https://www.youtube.com/embed/CRAWLER_VIDEO_ID" style="position:absolute;top:0;left:0;width:100%;height:100%;" frameborder="0" allowfullscreen></iframe>
</div>
-->

Inspecting a small pipe from the inside usually means an expensive commercial crawler. I designed and built one that fits a 4-inch pipe for about $284 in parts.

### What I did
- Designed the chassis, a custom sprocket and TPU tread profile, and a 0 to 45 degree splay mechanism that presses the treads against the pipe wall. The splay fixed a traction problem from the first pipe test.
- Ran all power and data over a single 50 ft PoE Ethernet tether. A Radxa Zero 3E with a PoE HAT powers the robot, provides the 12V motor rail, and streams live video back to a laptop.
- Wired the drive electronics (RP2040 for encoder processing, TB6612FNG motor driver) and put together the full bill of materials.

### Results
- Drives the full 50 ft tether length inside the pipe with live video and remote control
- About $284 to reproduce, with every 3D printed part costing under $8 combined
- Being written up as a journal paper with my PI

### Tools
Radxa Zero 3E, RP2040, PoE, CAD, 3D printing (PLA+, PETG, TPU)

<!-- TODO: add image, then remove these comment markers
<img src="/images/portfolio/crawler-cad.jpg" alt="Crawler CAD model" width="100%">
-->

I also run testing on a vertical-climbing pipe crawler built by the University of Michigan for our lab.
