# Module 7 / Motor comparison - DC motor

> Attributed pod/reference record, adapted from [Mei Zhengyong's source report](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task1-dc-motor/README.md).
> This page records the available evidence; it does not identify Felix as the operator.
> Felix's individual contribution remains in the module's personal-record section.

## Rig and control

The classroom record uses Arduino GIGA R1 WiFi M7 and a Didacta Mega-F5 shield.
M1 was physically identified as **D16/D17**, rather than selected from conflicting
generic diagrams. Software PWM runs at **500 Hz**. Separate programs retain an
automatic demonstration and a selectable, three-second Running Current trial.

| Command | D16 | D17 |
|---|---|---|
| Stop | LOW | LOW |
| Forward | PWM / HIGH at 100% | LOW |
| Reverse | LOW | PWM / HIGH at 100% |
| Both HIGH | Not used in the recorded program | No asserted brake behavior |

Forward and Reverse labels depend on the motor-lead orientation. The actual
driver's truth table and original source remain [documented upstream](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task1-dc-motor/README.md).

## Available results

The automatic START sequence commanded Forward/Reverse at 25%, followed by Forward
PWM at 25/50/75/100%. Each movement was limited to one second with stop gaps; the
final output was OFF. Mei reported expected direction and speed changes. Serial
commands alone are not proof of mechanical movement.

The later observation used **Forward, 50%, 3 seconds, UNI-T UT131C, DC 10 A range**,
with the meter in one motor lead. **Observed meter readings: 10-50 mA** (0.01-0.05 A).
These displays are not a precise steady-state current, startup peak or stall
current. **Stall Current: Not measured.**

## Interpretation and evidence limits

An H-bridge reverses terminal polarity. PWM changes drive time, while inductance,
inertia, load and back-EMF determine the actual speed and current. At a stopped
rotor back-EMF is small, which is why the largest running display cannot stand in
for stall current. RPM, torque and a calibrated current curve were not measured.

[Automatic source](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task1-dc-motor/src/main.cpp),
[Running Current source](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task1-dc-motor/src/running_current/main.cpp),
[original serial log](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task1-dc-motor/records/dc-motor-start01-com13-full.log).
The separate trial waits for SET/START and supports STOP; no blocked trial was
added. These records remain attributed to Mei, not presented as a Felix measurement.

![0.05 A display during the recorded DC trial](evidence/task1-06-dc-meter-0p05a.jpg)

![Original command sequence and final stop](records/dc-motor-start01-terminal.png)
