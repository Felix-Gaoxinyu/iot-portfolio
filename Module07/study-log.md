# Module 7 - Comparison, control rules and open evidence

AI-assisted review notes based on attributed source records. These do not replace
Felix's personal contribution and reflection.

## Comparing the actuators

| Actuator | Precision principle | Speed evidence | Control burden |
|---|---|---|---|
| Servo | Internal feedback in positional operation; requested angle is not a measured angle | Qualitative motion, no measured response rate | One pulse signal hides the internal loop; power and travel still matter |
| Stepper | Discrete open-loop increments; missed steps/backlash remain possible | Configured step rates, no measured shaft RPM | Phase sequence, pin order, acceleration and driver compatibility |
| DC motor | No commanded position without feedback | Qualitative PWM changes, no RPM curve | H-bridge polarity, duty, stop gaps and current protection |
| Solenoid | Binary plunger motion, no intermediate position control | One brief pulse demonstrated | Relay polarity, bounded ON time, cooldown and thermal limit |

## Task status in the source record

| Task | Documented | Explicit gap |
|---|---|---|
| 1 | Servo source, full/half Stepper trials, Holding, DC direction/PWM/current display | Servo type/angles/categorized currents; Stepper measured rotations/comparison/warmth; DC stall current |
| 2 | Hysteresis, state memory, button override and full source | Actual shaft angles and Felix's specific contribution unconfirmed |
| 3 | Pulse/cooldown and approx. 0.37 A display; 29.31 -> 28.81 C after one pulse | Continuous-ON 30/60 s thermal evidence, minute-long current drift, smell observation and justified ON-time limit |
| 4 | Wi-Fi AP/HTTP route, 27.62 C at phone, failure and recovery | Longer reliability and brownout root cause are useful additions |

Task 4 allows one route. MQTT and ESP-NOW are optional additional experiments;
they are not missing mandatory trials when the web-server route is chosen.

## Reading the results carefully

DC **Observed meter readings: 10-50 mA**, Forward 50%, three seconds, UT131C DC10A,
are not a precise steady current or startup peak. Servo approx. 4.3 mA remains
pending verification. Stepper 2048/4096 are executed command counts, not measured
360-degree rotations. **Stall Current: Not measured.**

The Task 3 temperature samples at 30/60/120 s follow one 500 ms pulse, so they
cannot establish the heating under continuous ON. The shared source configuration
uses relay GPIO23 / sensor GPIO4; Mei's earlier disabled commissioning program
used GPIO18 / GPIO23 and detected no sensor. The latter was not repaired merely
by importing a later experiment's records.

## What the failures teach

A relay switching event briefly preceded a sensor-disconnected message, but no
cause was isolated. Wi-Fi brownout was also observed on an earlier board; a board
change allowed the source-group test to proceed without proving a specific fault.
In both cases, distinguish a workaround from a root-cause diagnosis. The browser
test is stronger because it separately displayed sensor invalidity and network
failure, then showed a fresh reading after reconnection.

Follow-up should fill the measured gaps and identify the actual operator's role,
not invent values or transfer authorship. See [source records](SOURCES.md).
