---
title: "Modular Package Delivery Mechanism"
excerpt: "Rebuilt a package delivery mechanism for an autonomous vehicle that resizes to fit different boxes.<br/><img src='/images/portfolio/marco-card3.jpg' width='50%'>"
collection: portfolio
---

<img src="/images/portfolio/marco-partitions.jpg" alt="Leadscrew partitions and servo pushers" width="75%" style="display:block;margin:0 auto 0.5em;">
<p style="text-align:center;"><em>The partitions ride on leadscrews, with a servo pusher at the base of each one.</em></p>

Undergraduate research in the Controls and Mechatronics Research Lab. The mechanism rides on MARCO, the lab's autonomous delivery robot. I took over the prototype from an earlier thesis, tore it down with one other student, and rebuilt it.

<div style="display:flex;gap:8px;justify-content:center;margin:1em 0;">
<video src="/images/portfolio/video/marco-loading.mp4" poster="/images/portfolio/video/marco-loading.jpg" autoplay muted loop playsinline style="width:35%;border-radius:4px;"></video>
<video src="/images/portfolio/video/marco-actuators.mp4" poster="/images/portfolio/video/marco-actuators.jpg" autoplay muted loop playsinline style="width:35%;border-radius:4px;"></video>
</div>
<p style="text-align:center;"><em>Left: loading a box (2x). Right: the leadscrews moving the box through the mechanism (4x).</em></p>

### How it works
- Leadscrew driven partitions slide to fit each box, so it holds different sizes with no manual setup.
- Servo pushers on each side grip the box, and the rails slide it out the side for delivery. No gantry or robot arm.
- 12 actuators total: 8 leadscrew linear actuators and 4 servos, run from a Raspberry Pi and STM32 Blackpills.

### What I did
- Rebuilt it with new motor mounts, collars, belt spacers, and reworked guide rails so the dividers stop binding.
- Swapped motors and fixed the mounting to kill belt skip. Push time dropped from about 95 s to 20 s, and it now pushes a 22 lb box.
- Overhauled the electrical system: higher current H-bridges, a dedicated 5V 10A servo rail, a second STM32, and limit switches for homing.
- Wrote most of the control code: software limits, simultaneous rail and servo moves, a position tracker, and a keyboard jog teach pendant.

### Redesign
<img src="/images/portfolio/marco-redesign.jpg" alt="Rebuilt leadscrew frame before the covers went on" width="80%" style="display:block;margin:0 auto;">
<p style="text-align:center;"><em>The rebuilt frame with the leadscrew actuators and servos, before the covers went on.</em></p>

### Electrical upgrade
<div style="display:flex;gap:8px;align-items:flex-start;justify-content:center;">
<img src="/images/portfolio/marco-elec-before.jpg" alt="Original electronics" style="width:42.5%;border-radius:4px;">
<img src="/images/portfolio/marco-elec-after.jpg" alt="Upgraded electronics" style="width:42.5%;border-radius:4px;">
</div>
<p style="text-align:center;"><em>Left: the original prototype, with L298N drivers and a breadboard for the encoders. Right: the overhaul, with higher current H-bridges, a dedicated servo power rail, and terminal block power distribution.</em></p>
