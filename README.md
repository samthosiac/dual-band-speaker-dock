# 🎵 iPod Speaker Dock: Two-Channel Amplifier with LED Volume Meters

**An analog audio system for an iPod speaker dock: separate bass and treble paths built with op-amp active filters, plus LED meters that light up with the music.**

![Analog Circuits](https://img.shields.io/badge/analog-op--amp%20circuits-6A1B9A)
![Active Filters](https://img.shields.io/badge/design-active%20filters-1E88E5)
![Status](https://img.shields.io/badge/status-completed-brightgreen)
![Date](https://img.shields.io/badge/date-Fall%202026-blue)

By [Sam-Haendell Thosiac](https://sam-thosiac-portfolio.vercel.app/), Computer Engineering & Business Analytics, GWU.

---

## Overview

The final project for **ECE 2110 (Circuit Theory)** at George Washington University: design, build and present a working audio system that applies the filter and op-amp theory from the course. It was completed as a two-person team project with **Diego Mayor** and presented in December 2026.

| At a glance | |
|---|---|
| **Type** | Course final project (team of 2, with Diego Mayor) |
| **Outcome** | Working two-channel amplifier with LED volume meters, presented in class |
| **Skills** | Active filter design, op-amp circuits, analog prototyping, testing |
| **Builds on** | Course labs on filters and op-amp circuits (Experiments 11–12) |

## How it works

```
                 ┌──► Low-pass active filter ──► Bass channel ───┐
 Audio input ────┤                                               ├──► Speaker output
   (iPod)        └──► High-pass active filter ──► Treble channel ┘
                                   │
                                   └──► LED volume meters (light up with signal level)
```

- **Two channels:** the audio signal is split into a **bass** path and a **treble** path, each shaped by an **op-amp active filter**.
- **Amplification:** op-amp stages amplify each band.
- **LED meters:** a row of LEDs responds to the audio level, giving a live visual of the volume.

## What we did

1. **Designed** the filter and amplifier stages, with cutoff frequencies that split the audio into bass and treble.
2. **Prototyped** the two channels and the LED meter circuit on breadboards.
3. **Tested** each stage and then the complete system.
4. **Presented** the working dock as the ECE 2110 final project.

## Photos

Build photos, the circuit schematic and the presentation slides will be added here:

| Circuit schematic | Breadboard build | LED meters lit | Final dock |
|---|---|---|---|
| *coming soon* | *coming soon* | *coming soon* | *coming soon* |

## What I learned

- Turning **transfer functions and cutoff frequencies** from class into a circuit you can actually hear
- Debugging an analog system **stage by stage** before connecting everything together
- Working as a team on design decisions, the build and the final presentation

## Team

- **Sam-Haendell Thosiac**
- **Diego Mayor**

## Related projects

- [FM Radio Receiver](https://github.com/samthosiac/fm-radio-receiver): PCB assembly, debugging and a SolidWorks enclosure
- [Bluetooth Speaker Reverse Engineering](https://github.com/samthosiac/bluetooth-speaker-reverse-engineering): teardown, LED repair and USB-C upgrade assessment
