# Gopher Matrix Satellite

Gopher Matrix Satellite is a Gopher Satellite built on the
[Waveshare ESP32-S3-RGB-Matrix](https://docs.waveshare.com/ESP32-S3-RGB-Matrix)
board. It is a Home Assistant Assist voice satellite that will later drive two
64×64 HUB75 LED panels as a 128×64 display. The display is not part of the
firmware yet.

## Hardware

- Waveshare ESP32-S3-RGB-Matrix (ESP32-S3 with 32 MB octal flash and 16 MB
  octal PSRAM)
  - ES8311 speaker codec and NS4150B amplifier, with the included speaker
  - ES7210 ADC with two microphones
  - SHTC3 temperature and humidity sensor
  - PCF85063 real-time clock
- HC-SR501 PIR motion sensor (optional)
- 2× Waveshare RGB-Matrix-P2.5-64x64 panels (for the coming display)
- A 3D-printed wall frame, below

The board has no XMOS chip like the ReSpeaker Lite, so echo cancellation runs
on the ESP32-S3: the ES7210 records the speaker output as a reference next to
both microphones, and
[esp_audio_stack and esp_aec](https://github.com/n-IA-hane/esphome-audio-stack)
remove the speaker from the microphone signal.

### Frame

A 3D-printable wall frame is in [frame/](frame/). It holds both panels side by
side, with the board, its speaker and the PIR sensor in a rail underneath.
Outside size about 320 × 211 × 38 mm (W × H × D).

![The frame from the front, in translucent blue PETG](frame/preview-front.png)

| File | Part | Size (mm) | Notes |
| --- | --- | --- | --- |
| `ring-left.stl` | Left panel ring | 159.4 × 159.4 × 24 | Join holes and cable notch only on the inner (right) side |
| `ring-right.stl` | Right panel ring | 159.4 × 159.4 × 24 | Mirror of the left ring |
| `rail-left-speaker-pir.stl` | Left rail | 159.4 × 51 × 38 | Speaker grille and PIR window |
| `rail-right-board.stl` | Right rail | 159.4 × 51 × 38 | Board standoffs, mic openings, power cord notch |
| `gopher-matrix-frame.step` | All four parts | | For editing in other CAD tools |

Each part fits a 300 × 300 mm bed.

**Assembly:** each panel screws into its ring from behind. The two rings bolt
together at the middle seam, the two rails bolt together under it, and each
rail bolts to the bottom of its ring. The frame hangs on the keyholes at the
top corners of the rings. The HUB75 ribbon between the panels runs through the
notch at the seam, and the panel power leads drop into the rails through the
bottom notches.

### Bill of materials

**Printed parts**

| Qty | File | Material |
| --- | --- | --- |
| 1 | `ring-left.stl` | Translucent blue PETG |
| 1 | `ring-right.stl` | Translucent blue PETG |
| 1 | `rail-left-speaker-pir.stl` | Translucent blue PETG |
| 1 | `rail-right-board.stl` | Translucent blue PETG |

All four parts together are about 263 cm³ solid; expect roughly 200–250 g of
filament with normal walls and infill.

**Electronics**

| Qty | Part | Notes |
| --- | --- | --- |
| 1 | Waveshare ESP32-S3-RGB-Matrix | Ships with the speaker |
| 2 | Waveshare RGB-Matrix-P2.5-64x64 | Each comes with a HUB75 ribbon and a power lead |
| 1 | HC-SR501 PIR motion sensor | Wiring below |
| 3 | Female-to-female jumper wires | For the PIR |
| 1 | 5 V power supply, 10 A (50 W) | Two panels draw up to 20 W each, plus the board |
| 1 | CR1220 or CR2032 coin cell with an SH1.0 2-pin lead | Optional, for the clock |

**Fasteners**

| Qty | Part | Where |
| --- | --- | --- |
| 16 | M3 × 8–10 mm screw | Panel to ring, 8 per panel; about 6 mm should reach into the panel |
| 2 | M3 × 12 mm bolt | Ring to ring, through both side walls |
| 6 | M3 × 10 mm bolt | Rail to rail (2) and rail to ring (2 per side) |
| 8 | M3 nut | For the 8 bolts above |
| 16 | M3 washer | Both sides of the 8 bolts |
| 2 | M3 × 6 mm screw | Board onto the standoffs (2.6 mm pilot holes; the screw cuts its own thread) |
| 2 | M2 × 6 mm self-tapping screw | PIR onto its bosses (1.8 mm pilot holes) |
| 2–4 | Wall screw, head ≤ 8.5 mm, shank ≤ 4 mm, with wall plugs | Keyholes |

**Other**

- Double-sided foam tape or hot glue for the speaker; the left rail has a
  grille but no speaker holder.
- A few small cable ties for the ribbon and power leads.

**Not yet checked:** nothing has been printed or test-fitted. The board's hole
positions, mic positions, speaker size and PIR boss spacing were estimated from
photos, and the panel thickness is assumed to be 14 mm, so print one ring and
one rail first and test-fit them. Check overhangs in the slicer; some may need
supports.

## Features

- Wake words: Okay Nabu, Hey Jarvis and Hey Mycroft, plus "stop" to end a
  timer or an announcement, and "snooze"
- Voice timers; Home Assistant shows them in the device's timer list entity
- Media player with Sendspin support and announcements
- Echo cancellation and microphone gain controls
- Speaker and microphone mute switches
- Temperature, humidity and chip temperature sensors
- Motion sensor
- Clock that keeps time over a restart when a backup battery is fitted

## Installation

Make a config in the ESPHome dashboard that pulls the base from this
repository:

```yaml
packages:
  gopher-matrix:
    url: https://github.com/topi314/Gopher-Satellite
    ref: master
    files: [gopher-matrix-satellite/gopher-matrix-base.yaml]
    refresh: 1d

esphome:
  name: gopher-matrix
  friendly_name: Gopher Matrix
  name_add_mac_suffix: false

wifi:
  ap:
    ssid: "Gopher Matrix"
  ssid: !secret wifi_ssid
  password: !secret wifi_password
```

[gopher-matrix-dashboard.yaml](gopher-matrix-dashboard.yaml)
is the same config with a local include instead.

Flash it the first time over USB-C. Logs go to the built-in USB port, because
the usual UART pin is the I2S bit clock on this board. After that, updates go
over Wi-Fi.

If ESPHome says the base file does not exist in the repository, its cached copy
is old: set `refresh: always` once, or use Clean Build Files.

## Wiring

### PIR motion sensor

| HC-SR501 | Board |
| --- | --- |
| VCC | 5V screw terminal (the sensor needs 4.5 V or more) |
| OUT | IO46 on the GPIO header |
| GND | GND on the GPIO header |

Set the sensor's jumper to H (repeat trigger) and turn its hold-time pot to the
minimum. The firmware keeps Motion on for 30 seconds after the last movement.
IO46 is a strapping pin, but it only matters while BOOT is held at power-up.

### Clock battery

The battery connector (J4, SH1.0 2-pin) is optional. Use a non-rechargeable
CR1220 or CR2032: the board's charging parts are not fitted. The clock gets its
time from Home Assistant and keeps it while Home Assistant is unreachable.

### Panel power

The panels draw up to 20 W each. Feed them from a 5 V supply of 10 A or more,
running the 5 V and GND leads from the supply to each panel rather than
through the board.

## Credits

The firmware is based on
[Koala Satellite](https://github.com/formatBCE/Respeaker-ESPHome-integration/blob/main/readme/koala/README.md)
by [formatBCE](https://github.com/formatBCE) and on the
[Voice PE](https://github.com/esphome/home-assistant-voice-pe) firmware. The
echo cancellation setup for this board comes from
[chickymonkey/waveshare-rgb-matrix-driver-esp32-s3](https://github.com/chickymonkey/waveshare-rgb-matrix-driver-esp32-s3).
