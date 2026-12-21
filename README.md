# Gopher Satellite

Gopher Satellite is ESPHome firmware for DIY voice satellites for
[Home Assistant Assist](https://www.home-assistant.io/voice_control/). It is
based on [Koala Satellite](https://github.com/formatBCE/Respeaker-ESPHome-integration/blob/main/readme/koala/README.md)
by [formatBCE](https://github.com/formatBCE), adapted to the hardware I have.

## Devices

| Device | Hardware | Folder |
| --- | --- | --- |
| Gopher Satellite | Seeed ReSpeaker Lite with an ESP32-S3 | [gopher-satellite/](gopher-satellite/README.md) |
| Gopher Display Satellite | Same, plus an SH1106 128×64 OLED and a rotary encoder | [gopher-display-satellite/](gopher-display-satellite/README.md) |
| Gopher Matrix Satellite | Waveshare ESP32-S3-RGB-Matrix with two 64×64 LED panels | [gopher-matrix-satellite/](gopher-matrix-satellite/README.md) |

The ReSpeaker devices use the ReSpeaker Lite's XMOS XU316 chip for noise and
echo cancellation. Gopher Matrix Satellite has no such chip and cancels the echo on the
ESP32-S3 instead.

## Features

All devices have:

- Wake words: Okay Nabu, Hey Jarvis and Hey Mycroft, plus "stop" to end a
  timer or an announcement, and "snooze"
- Voice timers, shown in Home Assistant's timer list entity for the device
- A media player with announcements and Sendspin support
- Speaker and microphone mute switches
- Wake word sensitivity setting

Each device's README lists what it adds, its hardware and how to install it.

## Installation

Each device folder has a README with a ready-to-paste ESPHome config that
pulls the firmware from this repository, and a `*-dashboard.yaml` with a local
include for building from a copy of it.

## Credits

This firmware is almost entirely built on the work of others:

- [formatBCE](https://github.com/formatBCE): [Koala Satellite](https://github.com/formatBCE/Respeaker-ESPHome-integration/blob/main/readme/koala/README.md)
  and [Respeaker-ESPHome-integration](https://github.com/formatBCE/Respeaker-ESPHome-integration),
  which provides the ReSpeaker Lite component, the sounds and the snooze wake word
- [Nabu Casa](https://www.nabucasa.com/) and the [Voice PE](https://github.com/esphome/home-assistant-voice-pe)
  team, whose firmware this all started from
- [Home Assistant](https://www.home-assistant.io/) and [ESPHome](https://esphome.io/)
- [microWakeWord](https://github.com/OHF-Voice/micro-wake-word) for the wake word models
- Seeed, for the ReSpeaker Lite and their help debugging its software
- [n-IA-hane/esphome-audio-stack](https://github.com/n-IA-hane/esphome-audio-stack)
  for the echo cancellation on Gopher Matrix Satellite, and
  [chickymonkey/waveshare-rgb-matrix-driver-esp32-s3](https://github.com/chickymonkey/waveshare-rgb-matrix-driver-esp32-s3)
  for its setup on that board

## License

See [LICENSE.md](LICENSE.md).
