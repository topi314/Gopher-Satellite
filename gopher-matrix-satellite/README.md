# Gopher Matrix Satellite

Gopher Matrix Satellite is a Gopher Satellite built on the
[Waveshare ESP32-S3-RGB-Matrix](https://docs.waveshare.com/ESP32-S3-RGB-Matrix)
board. It is a Home Assistant Assist voice satellite that drives two 64×64
HUB75 LED panels as a 128×64 display, in a 3D-printed [wall frame](#frame).

## Hardware

- Waveshare ESP32-S3-RGB-Matrix (ESP32-S3 with 32 MB octal flash and 16 MB
  octal PSRAM)
  - ES8311 speaker codec and NS4150B amplifier, with the included speaker
  - ES7210 ADC with two microphones
  - SHTC3 temperature and humidity sensor
  - PCF85063 real-time clock
- HC-SR501 PIR motion sensor (optional)
- 2× Waveshare RGB-Matrix-P2.5-64x64 panels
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
| `ring-left.stl` | Left panel ring | 159.6 × 159.7 × 24 | Join holes and cable notch only on the inner (right) side |
| `ring-right.stl` | Right panel ring | 159.6 × 159.7 × 24 | Mirror of the left ring |
| `rail-left-speaker-pir.stl` | Left rail | 159.6 × 51 × 38 | Speaker grille and PIR window |
| `rail-right-board.stl` | Right rail | 159.6 × 51 × 38 | Board standoffs, mic openings, power jack cradle |
| `gopher-matrix-frame.step` | All four parts | | For editing in other CAD tools |

Each part fits a 300 × 300 mm bed.

**Assembly:** each panel screws into its ring from behind. The two rings bolt
together at the middle seam, the two rails bolt together under it, and each
rail bolts to the bottom of its ring. The frame hangs on the keyholes at the
top corners of the rings. The HUB75 ribbon between the panels runs through the
notch at the seam, and the panel power leads drop into the rails through the
bottom notches.

The panels have four small locating pins on the back, about 3 mm in diameter and
3 mm tall. They go into the 5 mm holes in the rings. Each ring has eight, so the
panel fits whichever way up it is; four stay empty.

The board goes in with its two screw holes at the top and its microphones facing
the front. Its speaker and GPIO plugs come out at the top, through the opening in
the rail. Plug them in and lead the wires to the back before bolting on the ring.

The power jack adapter slides into its cradle in the right rail from behind, with
the round end down through the slot in the floor. Hold it with two cable ties
through the slots in the cradle.

### Bill of materials

**Printed parts**

| Qty | File | Material |
| --- | --- | --- |
| 1 | `ring-left.stl` | Translucent blue PETG |
| 1 | `ring-right.stl` | Translucent blue PETG |
| 1 | `rail-left-speaker-pir.stl` | Translucent blue PETG |
| 1 | `rail-right-board.stl` | Translucent blue PETG |

All four parts together are about 268 cm³ solid; expect roughly 200–250 g of
filament with normal walls and infill.

**Electronics**

| Qty | Part | Notes |
| --- | --- | --- |
| 1 | Waveshare ESP32-S3-RGB-Matrix | Ships with the speaker |
| 2 | Waveshare RGB-Matrix-P2.5-64x64 | Each comes with a HUB75 ribbon and a power lead |
| 1 | HC-SR501 PIR motion sensor | Wiring below |
| 3 | Female-to-female jumper wires | For the PIR |
| 1 | Barrel jack to screw terminal adapter | 13.9 × 12.9 × 30 mm with a 10 mm round end. Many are rated for only 5 A: for more, wire the panels to the supply directly |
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
| 2 | M3 × 8 mm screw | Board onto the standoffs (2.6 mm pilot holes; the screw cuts its own thread) |
| 2 | M2 × 6 mm self-tapping screw | PIR onto its bosses (1.8 mm pilot holes) |
| 2–4 | Wall screw, head ≤ 8.5 mm, shank ≤ 4 mm, with wall plugs | Keyholes |

**Other**

- Double-sided foam tape or hot glue for the speaker; the left rail has a
  grille but no speaker holder.
- A few small cable ties for the ribbon and power leads.

**Not yet checked:** the current version has not been test-fitted. The panel pin
positions, mic positions, speaker size and PIR boss spacing were estimated from
photos, and the panel thickness is assumed to be 14 mm, so print one ring and
one rail first and test-fit them. Check overhangs in the slicer; some may need
supports.

## Features

- Display with the clock, weather, room air, music and running timers, and the
  voice assistant: what it heard and what it answers
- Messages on the display from Home Assistant automations
- Quiet CO2 warning, and reminders 30 and 15 minutes before calendar events
- Night mode: dark and silent, except for a ringing timer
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

## Display

![24 screens of the display, from the clock to the screensavers](preview-display.png)

The pictures are rendered from the firmware with sample data.

The display shows the first of these that applies:

1. A ringing timer
2. Nothing, if night mode is on or the display is off
3. A message from Home Assistant
4. The voice assistant, while it listens, thinks or replies
5. Widgets: the clock, and up to three more. First those with something going
   on (3D printers, washer, vacuum, rain in the next 3 hours), then weather, room
   air, the next event, dinner and a countdown to the next birthday or concert.
   If they do not all fit, they take turns. While music plays, its cover fills
   the left panel. Below them stay the timer that
   ends next and the playing music, from this device or else from Spotify. A red
   line tells if Wi-Fi or Home Assistant is not connected or the microphone is
   off.

| Entity | What it does |
| --- | --- |
| Night mode | Turns the display dark and the speaker silent. Wake words still work, and a ringing timer still lights up and sounds. |
| Display | Turns only the display off |
| Display brightness | 1–100 %, 15 % by default. Raise it only with a power supply that can feed the panels, see [Panel power](#panel-power). |
| CO2 warning, CO2 limit | Shows a line at the bottom and plays a quiet chime when the CO2 reaches the limit, 1800 ppm by default. The line stays until the CO2 is 200 ppm below, the chime repeats every 30 minutes. |
| Event reminders | Reminds 30 and 15 minutes before an event of the calendar |
| Reminder keywords | Which events: words from their titles, separated by commas. "raid hour" by default. |
| Saturday event reminders, Saturday events from | Also reminds of all Saturday events that start at this hour or later, 9 by default |
| Show weather, Show room air, Show music, ... | Turn single parts of the display off |
| Show walking gopher | A small gopher walks by every 5 minutes. It sleeps in a free spot at night, sweats in bad air, dances to music, and brings an umbrella, sunglasses or a spool of filament when it fits. |
| Show music visualizer | Bars next to the album cover. They are made up and do not follow the sound. |
| Screensaver, Screensaver style | Starts the screensaver, and which one: Game of Life, Matrix rain, fire, or all in turn |
| Screensaver without motion after, Display off without motion after | Minutes without a movement or voice command, 10 and 30 by default, 0 for never. They need the motion sensor and do nothing until it has noticed something since the last start. Timers, music and bad air hold the screensaver back. Messages and timers that ring still light up the display. |
| Costume | What the gopher wears. Automatic follows the calendar: Christmas, New Year, your birthday, Valentine's Day, carnival, St. Patrick's Day, Easter, Halloween, Oktoberfest and days with an event. Small decorations come along with it. |
| Show print thumbnail | Shows the slicer's picture of a running print once a minute, for the page duration. What is not printed yet is dark. |
| Page duration | Seconds that widgets are shown when they take turns, 10 by default |

The widgets show entities from Home Assistant. Set yours in your ESPHome config;
a widget without data is left out:

```yaml
substitutions:
  weather_entity: weather.forecast_home
  music_player_entity: media_player.gopher_matrix # from Music Assistant
  spotify_entity: media_player.spotify
  room_temperature_entity: sensor.living_room_temperature
  room_humidity_entity: sensor.living_room_humidity
  room_co2_entity: sensor.living_room_co2
  # Reminders. Events after noon are only shown on the same day.
  calendar_entity: calendar.events
  dinner_calendar_entity: calendar.mealie_dinner
  countdown_calendar_entities: calendar.concerts,calendar.birthdays
  # Up to three printers of the Moonraker integration: the start of their
  # entity ids
  printer_1_name: Printer
  printer_1_entities: sensor.printer
  # Month and day of your birthday
  birthday: "07-21"
  # From the LG ThinQ integration
  washer_status_entity: sensor.washer_current_status
  washer_end_entity: sensor.washer_remaining_time
  washer_total_entity: sensor.washer_total_time
  vacuum_name: Roomba
  vacuum_entity: vacuum.roomba
  # Timers of up to two other voice assistants
  other_timers_1_entity: timer_list.kitchen_timers
  other_timers_2_entity: timer_list.bedroom_timers
  # For album covers and print thumbnails
  home_assistant_url: http://homeassistant.local:8123
```

Night mode also holds back warnings and reminders. What is still due comes when
it ends.

The device asks Home Assistant for the forecast and the calendar events. This
needs "Allow the device to perform Home Assistant actions" in the device's
options in the ESPHome integration.

Automations can show a message. The action is named after the device:

```yaml
action: esphome.gopher_matrix_show_message
data:
  title: "Washer"
  message: "The laundry is done"
  color: "#00aaff"
  duration: 30 # seconds
  chime: true
```

`esphome.gopher_matrix_clear_message` removes it early.

### Good morning and good night

Two automations let you say "Okay Nabu, good morning" and "Okay Nabu, good
night". Replace the entities with yours:

```yaml
- alias: Good morning
  triggers:
    - trigger: conversation
      command: ["good morning", "guten morgen"]
  actions:
    - action: switch.turn_off
      target:
        entity_id: switch.gopher_matrix_night_mode
    - action: light.turn_on
      target:
        entity_id: light.living_room
    - set_conversation_response: "Good morning!"

- alias: Good night
  triggers:
    - trigger: conversation
      command: ["good night", "gute nacht"]
  actions:
    - action: light.turn_off
      target:
        entity_id: light.living_room
    - action: switch.turn_on
      target:
        entity_id: switch.gopher_matrix_night_mode
    - set_conversation_response: "Good night!"
```

## Wiring

### PIR motion sensor

| HC-SR501 | Board |
| --- | --- |
| VCC | 5V screw terminal (the sensor needs 4.5 V or more) |
| OUT | IO46 on the GPIO header |
| GND | GND on the GPIO header |

Set the sensor's jumper to H (repeat trigger) and turn its hold-time pot to the
minimum. The firmware keeps Motion on for 30 seconds after the last movement.
It reaches 3 to 7 m, set with the other pot, in a cone of about 110°. It only
notices movement, not somebody who sits still.
IO46 is a strapping pin, but it only matters while BOOT is held at power-up.

### Clock battery

The battery connector (J4, SH1.0 2-pin) is optional. Use a non-rechargeable
CR1220 or CR2032: the board's charging parts are not fitted. The clock gets its
time from Home Assistant and keeps it while Home Assistant is unreachable.

### Panels

Seen from the front, connect the board's HUB75 output to the input of the right
panel, and that panel's output to the input of the left one. If the
halves of the picture are swapped, swap the panels. If the colors are wrong or
the picture is garbled, see the comments under `display:` in
[gopher-matrix-base.yaml](gopher-matrix-base.yaml).

The ribbon carries no power: each panel also needs its own 5 V and GND lead.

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
