# Module 7 / Binary actuator - Drawer lock

> Attributed pod/reference record, adapted from [Mei Zhengyong's source report](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task3-drawer-lock/README.md).
> This page records the available evidence; it does not identify Felix as the operator.
> Felix's individual contribution remains in the module's personal-record section.

## Source rig and state machine

The shared experiment reported by LudwigMo uses relay **GPIO23**, DS18B20 **GPIO4**
and a button on **GPIO19**. The temperature probe uses 3.3 V and a reported measured
5.03 kohm DATA pull-up. A separate 12 V supply passes through relay COM/NO to the
two-wire solenoid. This is not the earlier local commissioning version that used
GPIO18/GPIO23 and detected no sensor.

A new button press is debounced for 30 ms, requests HIGH for **500 ms**, then LOW
and **5 s cooldown**. Presses while active or cooling are ignored. Temperature
conversions run asynchronously and are read while the relay is OFF.

## Current and housing-temperature record

The group reported visible latch motion after correcting a misplaced button wire.
Approximately **0.37 A** was displayed during the short activation. The record
does not separately resolve initial peak and steady holding current.

| Time from test start | Housing temperature |
|---|---:|
| Before pulse | 29.31 C |
| 30 s | 29.12 C |
| 60 s | 29.00 C |
| 120 s | 28.81 C |

The activation count remained **one** after a 500 ms pulse. The -0.50 C change is
a post-pulse observation, not temperature after continuous 30/60/120 s energization.
It does not establish a safe repeated-duty thermal limit.

[Latch demonstration](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/reference/partner-20261209/Module07/pictures/task3-lock-demo.mp4)
and [current video](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/reference/partner-20261209/Module07/pictures/task3-current-measurement.mp4).
Videos remain linked because this portfolio keeps image binaries only.

## Explanation and outstanding requirement

Coil current produces magnetic force and binary plunger motion, while resistance
produces heat. Bounded ON time and cooldown reduce accumulated heating, but a
thermal limit requires measurements under the intended duty cycle.

The official continuous-ON 30/60 s temperature evidence, minute-long current drift,
smell observation and thermally justified maximum ON time remain missing. A brief
sensor-disconnected message followed switching; its cause was not isolated.
External lock suppression was not added and internal suppression was not verified.

[Original group source](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task3-drawer-lock/reference/group-project/src/main.cpp)
prints a sensor error but does not inhibit future pulses on that basis. Its
HIGH-active assumption is specific to the source rig. It is an archived experiment,
not an instruction to flash an unknown relay. No hardware was operated for this update.

![Shared source lock rig](../reference/partner-20261209/Module07/pictures/task3-setup.jpg)

![Button and cooldown record](../reference/partner-20261209/Module07/pictures/task3-control-test.png)

![Initial temperature and single pulse](../reference/partner-20261209/Module07/pictures/task3-temperature-begin.png)

![30-second post-start observation](../reference/partner-20261209/Module07/pictures/task3-temperature-30s.png)

![60-second post-start observation](../reference/partner-20261209/Module07/pictures/task3-temperature-60s.png)

![120-second post-start observation](../reference/partner-20261209/Module07/pictures/task3-temperature-120s.png)
