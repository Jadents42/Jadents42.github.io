---
title: "NASA VITAL Coastal Buoy Sensor Core"
excerpt: "Senior capstone. Sensors lead on a $1.2M NASA funded coastal monitoring platform. Won 1st place in ESET at the Virtual Project Showcase (VPS)."
# TODO thumbnail: /images/portfolio/capstone-thumb.jpg
collection: portfolio
---

<!-- TODO: add YouTube video ID, then remove these comment markers
<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;margin-bottom:1em;">
<iframe src="https://www.youtube.com/embed/CAPSTONE_VIDEO_ID" style="position:absolute;top:0;left:0;width:100%;height:100%;" frameborder="0" allowfullscreen></iframe>
</div>
-->

**Award:** 1st place in ESET at the Virtual Project Showcase (VPS)

The VITAL program puts sensor buoys along the coast to monitor water conditions. Several capstone teams worked on it, and I was the sensors lead for ours.

### What I did
- Picked the sensors and wrote the sensor requirements the mechanical teams designed around.
- Our team designed 2 custom boards and built 9: a sensor core with a LoRa radio, GNSS, and SD logging, with sensor packs that daisy chain to the core over a CANopen bus.
- Integrated the sensors, CAN bus, and LoRaWAN on the boards. Set up the test bench and helped develop the schematics with our PCB designer.
- Brought up both boards: developed and debugged the firmware, probed the boards to track down faults, and fixed connector, power, and sensor issues that guided the hardware rework. Worked with our telemetry developer to get the data to the dashboard.

### Tools
STM32, STM32CubeIDE, KiCad, CANopen, LoRaWAN, GNSS, oscilloscope, multimeter

<!-- TODO: add image, then remove these comment markers
<img src="/images/portfolio/capstone-boards.jpg" alt="Sensor core and sensor pack boards" width="100%">
-->
