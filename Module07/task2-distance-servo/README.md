# Module 7 / Closed loop - Distance to Servo

> Attributed pod/reference record, adapted from [Mei Zhengyong's source report](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task2-distance-servo/README.md).
> This page records the available evidence; it does not identify Felix as the operator.
> Felix's individual contribution remains in the module's personal-record section.

## Decision rule

The source portfolio identifies this as the same group's experiment reported by
LudwigMo. Felix's specific participation remains to be confirmed in his personal
record. The recovered project uses VL53L0X SDA21/SCL22, Servo GPIO18 and an active-low
GPIO19 button. The carrier/Servo were reported powered at 5 V with common ground;
that is not a generic 5 V rating for the bare VL53L0X chip.

| Input | Command |
|---|---|
| Distance <= 300 mm | 120 degrees |
| Distance >= 350 mm | 60 degrees |
| Between thresholds | Keep previous state |
| Button pressed or invalid/timeout value | Default 60 degrees |

The Servo configuration is 50 Hz and 1000-2000 us. The project declares ESP32Servo
^3.0.9 and Pololu/VL53L0X; exact installed versions were not recovered.

## Recorded comparison

At distances 29.1,32.0,28.0,31.1,31.3,28.7 cm, the single-threshold calculation
changed target four times while the hysteresis command stayed at 120 degrees.
Only the hysteresis result drove the Servo. This is not a filmed physical test
of a separately driven single-threshold Servo.

At 31.7 cm the near-to-far trace retained 120 degrees while the far-to-near trace
retained 60 degrees. The button trace shows 25.3 cm/120 degrees, override to 60,
then 25.4 cm/120 after release. These are requested targets, not measured angles.

## Explanation and limits

Two boundaries create memory, so a value inside the band does not repeatedly
toggle the state. Button/fault handling has priority over distance control.
However, initialization failure halts before Servo attachment; the runtime
fallback is not a guarantee of a commanded position after every boot fault.
A sensor read and the loop delay also mean the override is not instantaneous.

[Recovered source](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task2-distance-servo/group-project/src/main.cpp)
and [configuration](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task2-distance-servo/group-project/platformio.ini)
are now available. No local build or new mechanical measurement is claimed.

![Source group sensor and Servo setup](evidence/task2-07-group-bench-setup.jpg)

![Single-threshold calculation and hysteresis target](../reference/partner-20261209/Module07/pictures/task2-threshold-comparison.png)

![Near-to-far state memory](../reference/partner-20261209/Module07/pictures/task2-hysteresis-near-to-far.png)

![Far-to-near state memory](../reference/partner-20261209/Module07/pictures/task2-hysteresis-far-to-near.png)

![Button override record](../reference/partner-20261209/Module07/pictures/task2-interlock.png)
