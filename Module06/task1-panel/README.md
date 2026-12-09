# Module 6 / Bench 1 - Matrix timing and power

> Attributed pod/reference record, adapted from [Mei Zhengyong's source report](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module06/task1-panel/README.md).
> This page records the available evidence; it does not identify Felix as the operator.
> Felix's individual contribution remains in the module's personal-record section.

## Method and configuration

The reference rig used an MH-ET LIVE ESP32 MiniKit, a 32 x 32 HUB75 panel and a
separate regulated 5 V / 4 A supply with common ground. This is **LudwigMo's
reference experiment**, imported through Mei's portfolio; it is not a new Felix
measurement. A corner pattern, white border and diagonal exposed orientation
and addressing errors. The reported one-column displacement was corrected using
`clkphase = false` in that setup.

| Signal | GPIO | Signal | GPIO |
|---|---:|---|---:|
| R1 / G1 / B1 | 25 / 26 / 27 | R2 / G2 / B2 | 14 / 12 / 13 |
| A / B | 23 / 19 | C / D | 5 / 17 |
| CLK / LAT | 16 / 4 | OE | 15 |

## Available measurements

| Setting | Voltage | Current | Calculated U x I |
|---|---:|---:|---:|
| 64/255 | 4.97 V | 0.36 A | 1.79 W |
| 128/255 | 5.06 V | 0.66 A | 3.34 W |
| 191/255 | 5.02 V | 0.91 A | 4.57 W |
| 255/255 | 4.92 V | 1.25 A | 6.15 W |

These are partner readings. The report's stable 100% setting is not a verified
power ceiling for Felix's panel. At 191/255 the recorded black/red/green/blue
currents were 0.05/0.50/0.31/0.20 A. Baseline subtraction gives 0.86 A for both
the sum of primaries and white-minus-black at the recorded precision.

Disconnected R1/R2 affected the colour in the corresponding panel half; loss of
A caused banding, CLK gave a white-looking display, LAT stretched blocks and OE
distorted the pattern. These are setup-dependent partner observations, not
universal fault signatures.

## Explanation and limits

CLK shifts colour bits, LAT latches them, A-D select one of sixteen row pairs and
OE gates the LEDs. Repeated row scans create the apparent complete image. Camera
bands can reflect scan timing rather than a faulty framebuffer.

The preserved [firmware](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module06/task1-panel/panel-esp32/src/main.cpp)
is a **later white measurement screen at 191/255**, with the corner pattern
commented out. It does not directly recreate the photographed pattern.
[Build configuration](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module06/task1-panel/panel-esp32/platformio.ini)
uses unpinned dependencies. No new build, flash or signal-disconnection test was
performed. Felix's own current measurements and ceiling remain unconfirmed.

## Design note

1. Use geometry that makes orientation errors visible.
2. Measure voltage and current before calculating power.
3. Keep panel power separate and signal grounds common.
4. Record the exact pattern and clock phase used for each observation.
5. Establish the actual rig's ceiling before increasing brightness.

![LudwigMo reference wiring](assets/partner-wiring.jpg)

![Reference corner pattern after timing correction](assets/partner-test-pattern.jpg)

![Reference voltage reading at 25 percent](assets/partner-voltage-25.jpg)
