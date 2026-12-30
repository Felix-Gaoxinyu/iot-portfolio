# Module 6 / Bench 2 - Breathing light with sensor input

> Attributed pod/reference record, adapted from [Mei Zhengyong's source report](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module06/task2-breathe/README.md).
> This page records the available evidence; it does not identify Felix as the operator.
> Felix's individual contribution remains in the module's personal-record section.

## Architecture and behavior

LudwigMo's reference separates acquisition on M5StickS3 from MiniKit HUB75 refresh.
The MiniKit updates a triangular breathing ramp every 20 ms, with a two-second
half-cycle. The Stick captures 256 microphone samples at 8 kHz, removes DC in its
RMS calculation, applies a noise floor and gain tracking, and sends a normalized
sound level. IMU X acceleration is mapped to a hue parameter.

| Link at 115200 baud / 8N1 | Connection | Meaning |
|---|---|---|
| Stick TX | G1/GPIO1 -> MiniKit GPIO32 RX | Newline-delimited L and H values |
| Reverse UART line | MiniKit GPIO33 TX -> G2/GPIO2 RX | Configured, unused by this reference protocol |
| Reference | GND -> GND | Common ground |

The HUB75 wiring is the [Bench 1 mapping](../task1-panel/README.md). The panel has
separate 5 V power; these are documented reference connections, not instructions
to rewire an installed game.

## Evidence and source inspection

The partner reported breathing in quiet conditions, a brightness response to a
table tap, and changing H values during tilt.
[Partner demonstration video](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module06/task2-breathe/assets/partner-breathe-and-listen.mp4).

| Input | Implementation in the saved source |
|---|---|
| L, 0-100 | Sound contribution above breathing baseline; expires after 300 ms |
| H, 0-255 | Hue stored, but not applied in a redraw |
| No fresh sound | Return to quiet breathing |

The panel fills blue during setup. Although `hueToColor()` exists, it is not
called after a received H change. Thus tilt-controlled colour is **not established**
by this snapshot. The reference baseline is 4-36 and sound can reach 96/255;
the runner's separate 48/255 limit is unaffected.

## Explanation and next check

Scheduling animation with `millis()` avoids a long animation delay, allowing
UART processing between updates. A timeout removes old sound input rather than
holding a stale loudness value indefinitely. Input filtering and a slower decay
make the brightness response less erratic.

The parameter path works at the software level for loudness, but a stored colour
parameter needs an actual redraw to change the pixels. A complete follow-up would
implement that redraw and capture tilt and microphone behavior on the actual rig.
No Felix bench test or new compilation is claimed.

## Source projects and design note

- [Panel source](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module06/task2-breathe/panel-esp32/src/main.cpp),
  [configuration](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module06/task2-breathe/panel-esp32/platformio.ini).
- [Stick source](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module06/task2-breathe/stick-s3/src/main.cpp),
  [configuration](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module06/task2-breathe/stick-s3/platformio.ini).

1. Split sensor acquisition from display refresh.
2. Transfer bounded parameters rather than full image frames.
3. Schedule the breathing ramp without a long delay.
4. Expire stale input and keep a quiet fallback.
5. Verify the complete sensor-to-pixel path before claiming an interaction.
