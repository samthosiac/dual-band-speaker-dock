# 🎵 Speaker Dock: Two-Channel Amplifier with LED Volume Meters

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

![The finished dock playing music, with the green and red LED meters lit](images/dock-demo.gif)

*The finished dock: both channels playing, with the green and red LED meters.*

## How it works

![Block diagram of the treble and bass channels](images/block-diagram.png)

One audio source (300 mVrms, 20 Hz–20 kHz) feeds two independent channels that share a ±12 V supply. Each channel has the same chain:

1. **Band-pass filter:** an op-amp high-pass stage followed by an op-amp low-pass stage (LM741, unity gain).
2. **Volume:** a 10 kΩ potentiometer.
3. **Power amplifier:** an LM386 at gain 20 with a Zobel network.
4. **Output capacitor** into a **6 Ω speaker**, sized for 1 W (2.45 Vrms).
5. **LED meter:** the speaker signal goes to 5 LM741 comparators. A reference ladder (220 kΩ + 5 × 10 kΩ) sets the 5 levels from 0.44 V to 2.22 V, and the LED bar lights from the bottom up.

**Why two stages per channel?** The bass channel works mainly as a **low-pass**: it keeps everything below about 5 kHz, such as kick drums, bass lines and the body of vocals. Its 145 Hz high-pass only removes the deepest rumble the small speaker can't reproduce. The treble channel works mainly as a **high-pass**: it keeps everything above about 4.4 kHz, such as cymbals, hi-hats and the "s" and "t" sounds in vocals. Its 10 kHz low-pass only trims hiss at the very top. The second stage in each channel sets the other edge of its band. When a song hits a heavy beat, the red bass meter jumps; when the cymbals come in, the green treble meter does.

| | Treble (channel 1) | Bass (channel 2) |
|---|---|---|
| **Assigned band** | 4.38 kHz – 10 kHz | 150 Hz – 5.13 kHz |
| **High-pass** | 4.42 kHz (3.6 kΩ, 10 nF) | 145 Hz (110 kΩ, 10 nF) |
| **Low-pass** | 9.95 kHz (1.6 kΩ, 10 nF) | 5.31 kHz (3 kΩ, 10 nF) |
| **Output capacitor** | 330 µF (80 Hz corner) | 2 × 330 µF (40 Hz corner) |
| **LED meter** | Green, U7–U11 | Red, U18–U22 |
| **Chips** | 2 × LM741 filter, LM386, 5 × LM741 comparators | same |

## Final build

![Final build in its enclosure: two speakers on top, the full circuit below](images/dock-enclosure.jpg)

*Final build in its enclosure: two 6 Ω speakers on top, the full two-channel circuit below.*

## Schematic

![Complete Multisim schematic of both channels](images/schematic-multisim.png)

*Complete Multisim schematic. Top: treble channel and green meter. Bottom: bass channel and red meter.*

## Build and test

| Breadboard with both speakers | Breadboard build | 1 kHz test signal on the oscilloscope |
|---|---|---|
| ![Breadboard build with both speakers and the LED meters](images/breadboard-speakers.png) | ![Top view of the breadboard](images/breadboard-top.png) | ![Keysight oscilloscope showing a clean sine wave](images/oscilloscope-1khz.png) |

### Testing on the breadboard

The project was tested in stages before the circuit moved into the enclosure. The clip below follows those stages in order:

1. **Bass channel only (0:00–0:06):** the first time the bass channel worked, with its LED meter reacting to the music.
2. **Bass and treble test (0:06–0:18):** both channels on the board, adjusting the volume and checking each meter.
3. **Full music test (0:18–0:24):** both channels playing music together, with both LED meters lit.


https://github.com/user-attachments/assets/5526c204-90b9-41e0-948a-4b7daa9773af



Every result was checked three ways: **calculated** by hand, **simulated** in Multisim, and **measured** on the bench.

### Simulation

| Bass: filter output and speaker at 1 kHz | Treble: filter output and speaker |
|---|---|
| ![Multisim transient of the bass channel](images/transient-bass.png) | ![Multisim transient of the treble channel](images/transient-treble.png) |

At 1 kHz with 300 mVrms in, the bass filter output was 292 mVrms in simulation against 291.8 mVrms calculated (+0.1 %).

### Results

| Quantity | Treble calc | Treble sim | Treble meas | Bass calc | Bass sim | Bass meas |
|---|---|---|---|---|---|---|
| Band at 0.707 of peak | 2.59 – 16.96 kHz | 2.59 – 16.94 kHz | 2.59 – 16.96 kHz | 137 Hz – 5.59 kHz | 137 Hz – 5.56 kHz | 137 Hz – ~5.1 kHz |
| Peak filter gain | 0.692 (−3.2 dB) | 0.693 | 0.703 | 0.973 (−0.24 dB) | 0.973 | 1.003 |
| Vout at 1 W | 2.449 Vrms | 2.445 Vrms | — | 2.449 Vrms | 2.407 Vrms | — |
| Power gain at 1 W | 47.5 dB | 47.5 dB | — | 61.0 dB | 60.8 dB | — |
| Volume range | up to +22.6 dB | — | −24.9 to +22.3 dB | up to +23.0 dB | — | −25.5 to +21.6 dB |
| LED thresholds | 0.44 – 2.22 V | 0.34 – 1.87 V | 0.49 – 2.21 V | 0.44 – 2.22 V | 0.34 – 1.87 V | 0.43 – 1.91 V |

At the edges of each assigned band, the measured filter output stayed within 2.3 % of the calculated value.

### LED meter thresholds

![Turn-on threshold of each LED level: calculated, simulated and measured](images/led-thresholds-chart.png)

The speaker voltage at which each LED level turned on. The Multisim values came out 16–23 % below the hand calculation because the simulation includes the comparators loading the reference ladder. The bench values landed close to the calculation; the largest gaps were treble level 1 (+10.5 %) and bass level 5 (−14 %).

## Demo

The finished dock playing music, with sound:



https://github.com/user-attachments/assets/bb4e49ae-ec80-4ac4-9e6f-6c7f41d97107



## What I learned

- Turning **transfer functions and cutoff frequencies** from class into a circuit you can actually hear
- Comparing **hand calculations, Multisim and bench measurements**, and explaining where they differ
- Debugging an analog system **stage by stage** before connecting everything together
- Working as a team on design decisions, the build and the final presentation

## Team

- **Sam-Haendell Thosiac**
- **Diego Mayor**

## Related projects

- [FM Radio Receiver](https://github.com/samthosiac/fm-radio-receiver): PCB assembly, debugging and a SolidWorks enclosure
- [Bluetooth Speaker Reverse Engineering](https://github.com/samthosiac/bluetooth-speaker-reverse-engineering): teardown, LED repair and USB-C upgrade assessment
