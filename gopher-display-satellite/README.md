# Gopher Display Satellite

Gopher Display Satellite is the [Gopher Satellite](../gopher-satellite/README.md) with an OLED display and a
rotary encoder: it shows the voice assistant state, timers and what Music
Assistant is playing, and the knob controls the volume and the music.

## Hardware

Everything from [Gopher Satellite](../gopher-satellite/README.md), plus:

| Part | Pins |
| --- | --- |
| SH1106 128×64 OLED, I2C | SDA GPIO11, SCL GPIO10 |
| Rotary encoder | A GPIO47, B GPIO21, button GPIO38 |

## Features

Everything from Gopher Satellite, plus:

- A main page with the voice assistant state and the media player
- A page for a ringing timer, with its name
- A settings menu, opened with the encoder button
- Volume on the encoder, play/pause on its button

## Installation

Make a config in the ESPHome dashboard that pulls the base from this
repository:

```yaml
packages:
  gopher-satellite:
    url: https://github.com/topi314/Gopher-Satellite
    ref: master
    files:
      - path: gopher-display-satellite/gopher-display-base.yaml
        vars:
          # Music Assistant media player entity of this device
          media_player_entity_id: "media_player.gopher_satellite_media_player_2"
          display_flip_x: false
          display_flip_y: false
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

| Variable | Meaning |
| --- | --- |
| `media_player_entity_id` | The Music Assistant media player of this device, whose track the display shows |
| `display_flip_x`, `display_flip_y` | Mirror the display horizontally or vertically, depending on how it is mounted |

For a hidden Wi-Fi network, add `substitutions: {hidden_ssid: "true"}` to your
config.

The display font, [fonts/Tahoma.ttf](fonts/Tahoma.ttf), comes with the package;
there is nothing to copy.

[gopher-display-dashboard.yaml](gopher-display-dashboard.yaml) is the same
config with a local include, for building from a copy of this repository.

If ESPHome says the base file does not exist in the repository, its cached copy
is old: set `refresh: always` once, or use Clean Build Files.

See the [main README](../README.md) for credits.
