# Module 7 / Motor comparison - Servo

> Attributed pod/reference record, adapted from [Mei Zhengyong's source report](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task1-servo/README.md).
> This page records the available evidence; it does not identify Felix as the operator.
> Felix's individual contribution remains in the module's personal-record section.

## Command and hardware

Mei's ESP32 MiniKit uses **GPIO18**, **50 Hz**, **1000-2000 us** pulses and
**ESP32Servo 1.2.1**. The label identifies an SG90. The original library Sweep and
the working backup are preserved upstream; the later fixed program requests
0, 90 and 180 degrees for two seconds each.

## Evidence ledger

| Available record | What it establishes |
|---|---|
| Reported Sweep motion | Qualitative back-and-forth motion on Mei's rig |
| Fixed target source | Requested positions, not independently measured angles |
| 4.67 V photograph | A voltage display, not a current |
| Approx. 4.3 mA report / meter photographs | Pending verification; range/socket and operating condition unclear |

The general response that behavior was as expected does not identify a modified
versus positional Servo or provide protractor angles. Idle, moving and blocked
current categories remain unmeasured/unsupported; no numerical values are supplied
for them here. The label alone cannot establish the feedback mechanism.

## Interpretation

A positional hobby Servo compares its internal angle feedback with the pulse-width
setpoint. It powers the internal motor until the error is small, then holds the
target. Pulse width requests position rather than directly setting motor power.
This explains both position holding and the extra heating that can occur when a
target is beyond the available travel.

## Source and next evidence

[Current source](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task1-servo/src/main.cpp),
[configuration](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task1-servo/platformio.ini), and
[working Sweep backup](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task1-servo/backups/sweep-working/src/main.cpp).
To finish the physical record, identify actual behavior, check measured angles
and record current conditions. This page does not authorize blocked tests or claim
that Felix operated the rig.

![SG90 label from Mei record](evidence/servo-sg90-label.jpg)

![Voltage display 4.67 V](evidence/task1-01-servo-voltage-4p67v.jpg)

![Provisional meter display; condition not verified](evidence/task1-02-servo-meter-4p3.jpg)
