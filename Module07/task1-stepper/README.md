# Module 7 / Motor comparison - Stepper

> Attributed pod/reference record, adapted from [Mei Zhengyong's source report](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task1-stepper/README.md).
> This page records the available evidence; it does not identify Felix as the operator.
> Felix's individual contribution remains in the module's personal-record section.

## Drive method

Mei's ESP32 DevKit controls a 5 V 28BYJ-48 through a compatible four-input driver.
IN1-IN4 use GPIO18,19,21,22. The AccelStepper constructor order is **18,21,19,22**
to match phase order; it is not a physical wiring change.

The first-light program was the original TinyStepper_28BYJ_48 1.0.0 Example1.
Later trials use AccelStepper 1.64: FULL4WIRE for a two-phase-on full-step
sequence and HALF4WIRE for the alternating single/two-phase sequence.
[Excitation audit](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task1-stepper/EXCITATION_AUDIT.md).

## Commands versus observations

| Trial | Executed command | Evidence limit |
|---|---|---|
| Full-step | 2048 steps, maximum 100 steps/s | Actual 360-degree output rotation not measured |
| Half-step | 4096 half-steps, 200 half-steps/s | Actual angle not measured; completion prefix partly corrupted |
| Holding | 32-step short move, hold at most 3 s, total excitation at most 8 s | Completion screenshot; position and specific warmth not measured |

The original half-step capture remains unchanged upstream. Command counts based
on nominal motor/gear geometry are not measured shaft revolutions. The Holding
program waited for an operator ARM command and switched outputs OFF at its limit.
No automatic stall trial is part of these records.

## Interpretation and outstanding work

Successive coil states move the magnetic equilibrium in discrete increments.
Half-step inserts intermediate states; holding torque keeps coils energized and
dissipates heat even without motion. Open-loop counts cannot reveal lost steps or
gearbox backlash. Smaller commanded increments therefore do not establish higher
measured accuracy by themselves.

The explicit practical gaps are measured output rotation, a recorded full/half
smoothness/force comparison and Holding warmth. [Source](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/tree/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task1-stepper/src/),
[configuration](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task1-stepper/platformio.ini) and
[original captures](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/tree/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task1-stepper/records/) stay in the code repository.

![Shared source Stepper and driver setup](evidence/task1-05-stepper-driver-setup.jpg)

![Recorded Holding completion, not a measured angle](evidence/holding-completed-terminal.png)
