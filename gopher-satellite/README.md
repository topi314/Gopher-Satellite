# Gopher Satellite

The plain Gopher Satellite: a Home Assistant Assist voice satellite on the
Seeed ReSpeaker Lite with an ESP32-S3, built on
[Koala Satellite](https://github.com/formatBCE/Respeaker-ESPHome-integration/blob/main/readme/koala/README.md).

## Hardware

- Seeed ReSpeaker Lite with an ESP32-S3
  - two microphones and the XMOS XU316 chip for noise and echo cancellation
  - AIC3204 codec with speaker output and a 3.5 mm line-out jack
  - onboard RGB LED
- A speaker

The firmware updates the XMOS chip itself when its firmware is out of date.

### Case

A 3D-printable case is in [case/](case/). The body is 86.5 × 92 × 36 mm.

![The blue case body and bottom cover, the red and blue button caps and the translucent LED cover](case/preview.png)

| File | Part |
| --- | --- |
| `case-body.stl` | The case body, with the speaker grille |
| `case-bottom.stl` | The bottom cover, a press fit into the body |
| `case-button.stl` | The button cap |
| `case-led.stl` | The light guide for the RGB LED |
| `case.step` | All four parts with their colors, for editing in other CAD tools |

The top has two 6 mm button holes, a 7 mm hole for the LED cover and two 2 mm
microphone holes; the side has openings for USB-C and the 3.5 mm jack. Inside,
a 52 mm recess holds the speaker under the grille.

### Bill of materials

**Printed parts**

| Qty | File | Material |
| --- | --- | --- |
| 1 | `case-body.stl` | Blue PETG |
| 1 | `case-bottom.stl` | Blue PETG |
| 1 | `case-button.stl` | Red PETG |
| 1 | `case-button.stl` | Blue PETG |
| 1 | `case-led.stl` | Translucent PETG |

All four parts together are about 58 cm³ solid; expect roughly 50–70 g of
filament with normal walls and infill.

**Electronics**

| Qty | Part | Notes |
| --- | --- | --- |
| 1 | Seeed ReSpeaker Lite with an ESP32-S3 | |
| 1 | Speaker, about 50 mm round | Sits in the 52 mm recess under the grille |
| 1 | USB-C cable and 5 V USB power supply | |

The case needs no screws: the bottom cover is a press fit.

## Features

- Wake words: Okay Nabu, Hey Jarvis and Hey Mycroft, plus "stop" to end a
  timer or an announcement, and "snooze"
- Voice timers, shown in Home Assistant's timer list entity for the device
- A media player with announcements and Sendspin support
- Speaker and microphone mute switches, and the mic mute button
- User button with single, double, triple and long press, sent to Home
  Assistant as events
- RGB LED for the voice assistant state, timers and mute
- Sounds for the jack being plugged in or out
- Wake word sensitivity setting

## Installation

Make a config in the ESPHome dashboard that pulls the base from this
repository:

```yaml
packages:
  gopher-satellite:
    url: https://github.com/topi314/Gopher-Satellite
    ref: master
    files: [gopher-satellite/gopher-base.yaml]
    refresh: 1d

esphome:
  name: gopher-satellite
  friendly_name: Gopher Satellite
  name_add_mac_suffix: false

wifi:
  ap:
    ssid: "Gopher Satellite"
  ssid: !secret wifi_ssid
  password: !secret wifi_password
```

[gopher-dashboard.yaml](gopher-dashboard.yaml) is the same config with a local
include, for building from a copy of this repository.

If ESPHome says the base file does not exist in the repository, its cached copy
is old: set `refresh: always` once, or use Clean Build Files.

See the [main README](../README.md) for credits.
