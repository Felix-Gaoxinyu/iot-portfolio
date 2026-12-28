# Module 08 — Motion Pool

## My personal record

I am Gao Xinyu (Felix). Motion Pool was our shared final project. We wanted a player to aim and shoot in a browser-based 3D pool game using a physical cue, with the HUB75 panel showing shot and score feedback. We used ESP-NOW between the two embedded nodes and a USB link to the laptop.

### My actual contribution

- **Hardware wiring.** I worked on connecting the ESP32 MiniKit, level shifter and HUB75 panel, including the independent 5 V panel supply. I helped bring up the StickS3 and check the sensor connections. The BMI270 uses the internal I²C bus at 0x68. The external Grove VL53L0X responded at 0x29 during bench testing. The game profile leaves its supply off to reduce power consumption.
- **Fault diagnosis and timing.** I helped diagnose the controller during the transition from wired bench bring-up to wireless play. In the final setup, the StickS3 runs from its battery, sends sensor frames to the MiniKit by ESP-NOW, and receives application acknowledgements. The MiniKit keeps a USB serial link to the laptop. For timing diagnosis I looked at individual stages, including radio reception, bridge dispatch, browser acknowledgement, and the game state update. We identified game animation and update scheduling as separate sources of delay.
- **Six-axis orientation and direction checks.** I worked on mapping the BMI270 axes to the mounted cue. We compared static samples, left and right rotations, shaft twist, and controlled forward movement. A twist exercise showed a dominant GY response of about 161 °/s. A forward trial showed acceleration increasing along positive Y and reversing during braking. These checks established the direction for that mount. Absolute angular error and calibration across multiple inclinations remain open.

The source and presentation are shared team artifacts. [Mei Zhengyong](https://github.com/SuYLanM) documents his software implementation, browser debugging, and presentation work in his [individual portfolio entry](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/main/Module08/submission/Motion-Pool-Individual-Portfolio.md).

### Architecture and safe state

The StickS3 streams at roughly 50 packets per second during ordinary operation. The MiniKit forwards frames to the laptop over USB serial and refreshes the 32 × 32 LED panel. The Python bridge estimates the stationary gyro bias, filters motion data and sends commands to the game. Game state returns over USB. The MiniKit can show link loss and expire stale game values locally while it stays powered. The panel brightness is fixed at 48 out of 255. The motion filter currently runs on the laptop.

The accelerometer gives a gravity reference when the cue is still. Once the cue moves, the same readings also contain linear acceleration. The gyroscope supplies rotation rate, which the software integrates for relative aiming. The software subtracts estimated gravity before mapping forward acceleration to a game power percentage. A controller fault blocks new hardware shots. Recovery returns the game to aiming and requires fresh input.

### Shared measurements and fault tests

| Check | Recorded observation |
| --- | --- |
| Orientation and unwanted motion | A fast twist once produced a 17.3% false shot. The team separated shaft rotation from axial acceleration and added a rapid-roll guard. In a later locked shake test the cue ball stayed still and no new shot ID appeared. |
| Host timing after optimization | One real stroke produced 74.8% power. The host log shows 5 ms from dispatch to browser acceptance and 67 ms to its first logged ball-motion report. The timing starts after the host has recognized the physical stroke. |
| Sensor resolution and uncertainty | The gyro conversion is 0.0610 °/s per count. The standard quantization component is about 0.0176 °/s under a uniform model. The team's 467 valid stationary samples gave a Y gyro mean of +0.418 °/s and sample standard deviation of 0.110 °/s. Full angular calibration and combined uncertainty remain open. |
| Wireless disconnect and recovery | The MiniKit confirmed LOST and then AIM. The browser hid the cue while disconnected and the cumulative shot count held at 11 in the recovery test. |
| Actuator command timing | Median USB serial command-to-acknowledgement time was 22 ms for both HIT and SCORE. Visible LED response and panel current still require separate bench measurements. |

### Study log and evidence

Our acceptance checks were that rotating the physical cue moves the virtual aim, a forward stroke can produce one shot, and disconnecting or restarting the controller produces no unintended shot. The [shared project submission](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/tree/main/Module08/submission) contains the source, system boundary, slide deck and demo. The [stroke data archive](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/main/Module08/submission/Motion-Pool-Stroke-Detection-Data.zip) contains the raw IMU windows and the known early trigger. These are shared team records. The course requirements come from [Module 8](https://github.com/iotempire/iotempire-teaching/blob/main/full-classes/hsbi-sensors-actuators-10d/modules/08-final-project.md).

## My reflection

At first I suspected the connection when the game felt slow. Following each event from the sensor to the panel and browser made me separate packet delivery from game behaviour. The software was still replaying a backswing after the real cue had already moved. The team shortened that animation and dispatched control events as they became ready. Timestamps let me see when commands were accepted, while a camera would be needed to tell when the player first saw the ball move.

I also learned that deciding which axis represents forward motion is part of the mechanical setup. Once we attached the board to the cue, a twist could send a strong gyro signal and create acceleration that looked like part of a stroke. Comparing deliberate twist with deliberate forward motion gave me a way to check the axis and its sign. A static acceleration reading helped establish the gravity direction. For a stronger angle check, I would use known fixture angles in both directions, repeat each pose and report measured error and repeatability.

Next time I would record wired and wireless trials with the same motion and capture the cue, screen and LED panel in one high-frame-rate video. That would give us a common time reference for a fair comparison and a measure the player can relate to. I used AI assistance to structure this entry and checked its numerical claims against the recorded project evidence.
