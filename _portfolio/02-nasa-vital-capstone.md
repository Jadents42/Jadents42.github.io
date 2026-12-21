---
title: "NASA VITAL Coastal Buoy Sensor Core"
excerpt: "Senior capstone. Sensors lead on a $1.2M NASA funded coastal monitoring platform. Won 1st place in ESET at the Virtual Project Showcase (VPS).<br/><img src='/images/portfolio/capstone-card3.jpg' width='29.2%'>"
collection: portfolio
---

<img src="/images/portfolio/capstone-stand3.jpg" alt="Sensor core and sensor packs on the test stand" width="65%" style="display:block;margin:0 auto;">
<p style="text-align:center;"><em>The full system on the test stand: sensor cores and daisy chained sensor packs on the rail.</em></p>

**Award:** 1st place in ESET at the Virtual Project Showcase (VPS)

NASA's VITAL program aims to create low cost buoys that can monitor coastal environmental conditions. The project spans 3 current teams and future teams. Our team built the sensor core electronics and telemetry, and I was the sensors lead.

### What I did
- Picked the sensors and wrote the sensor requirements.
- Our team designed 2 custom boards and built 9: a sensor core with a LoRa radio, GNSS, and SD logging, with sensor packs that daisy chain to the core over a CANopen bus.
- Got the sensors, CAN bus, and LoRaWAN working on the boards. Set up the test bench and helped develop the schematics with our PCB designer.
- Brought up both boards: developed and debugged the firmware, probed the boards to track down faults, and fixed connector, power, and sensor issues that guided the hardware rework. Worked with our telemetry developer to get the data to the dashboard, with 3 sensor cores running as a network of LoRaWAN nodes.
- Calibrated all the sensors and made the test solutions to check them against.

<img src="/images/portfolio/capstone-bench.jpg" alt="Test bench during board bring-up" width="80%" style="display:block;margin:0 auto;">
<p style="text-align:center;"><em>The test bench during bring-up: cores and packs spread out, wired, and talking before they went on the stand.</em></p>

### Results
- The sensor core, two sensor packs, and the LoRaWAN gateway ran end to end on the bench, with every sensor responding live on the dashboard

### Tools
STM32, STM32CubeIDE, KiCad, CANopen, LoRaWAN, GNSS, oscilloscope, multimeter

### From our VPS video
<div style="display:flex;gap:8px;margin-bottom:1em;">
<div style="width:33%;text-align:center;font-size:0.85em;"><video src="/images/portfolio/video/capstone-chain.mp4" poster="/images/portfolio/video/capstone-chain.jpg" autoplay muted loop playsinline style="width:100%;border-radius:4px;"></video><em>Packs daisy chain to the core</em></div>
<div style="width:33%;text-align:center;font-size:0.85em;"><video src="/images/portfolio/video/capstone-plugin.mp4" poster="/images/portfolio/video/capstone-plugin.jpg" autoplay muted loop playsinline style="width:100%;border-radius:4px;"></video><em>Plugging a pack into the chain</em></div>
<div style="width:33%;text-align:center;font-size:0.85em;"><video src="/images/portfolio/video/capstone-sensor.mp4" poster="/images/portfolio/video/capstone-sensor.jpg" autoplay muted loop playsinline style="width:100%;border-radius:4px;"></video><em>Live readings on the dashboard</em></div>
</div>

### Hardware
<div style="display:flex;gap:8px;align-items:flex-start;">
<img src="/images/portfolio/capstone-core.jpg" alt="Sensor core board" style="width:33%;border-radius:4px;">
<img src="/images/portfolio/capstone-pack.jpg" alt="Sensor pack board" style="width:33%;border-radius:4px;">
<img src="/images/portfolio/capstone-linked2.jpg" alt="Core and pack linked" style="width:33%;border-radius:4px;">
</div>
<p style="text-align:center;"><em>The sensor core (LoRa, GNSS, SD), a sensor pack, and the two talking over CAN.</em></p>

<img src="/images/portfolio/capstone-basestation.jpg" alt="Base station receiving live LoRa packets" width="80%" style="display:block;margin:0 auto;">
<p style="text-align:center;"><em>The base station receiving live LoRa packets with none lost and successfully POSTing them to the dashboard, including readings from a pack that reached the core over CAN.</em></p>
