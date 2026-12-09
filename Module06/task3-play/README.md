# Module 6 / Installation - A pocket runner

> Attributed pod/reference record, adapted from [Mei Zhengyong's source report](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module06/task3-play/README.md).
> This page records the available evidence; it does not identify Felix as the operator.
> Felix's individual contribution remains in the module's personal-record section.

## Interaction concept

A handheld button controller and a small LED installation form an obstacle-dodging
game. Mei's source record describes an original red-cap pixel runner, with the
MiniKit handling gravity, collisions, obstacles and score, while M5StickS3 handles
input and status. This is Mei's recorded implementation, not an asserted Felix build.

## Input and display route

| Action | UART command | Display response |
|---|---|---|
| Button A | J followed by newline | Start / jump |
| Button B | R followed by newline | Reset |
| Panel status | READY, RUNNING, GAMEOVER, S score | Handheld status / score |

Use the [documented HUB75 pin map](../task1-panel/README.md). The UART pair is
Stick G1 TX -> MiniKit GPIO32 RX and MiniKit GPIO33 TX -> Stick G2 RX, with common
ground, at 115200 baud. Panel power is separate 5 V / 4 A. The game source limits
brightness to **48/255** and schedules approximately 30 FPS updates using `millis()`.

## Recorded outcome

Mei's 28 November record reports successful compilation and hash-verified upload
to both boards. Photographs show the ready screen and game-over/score screens.
The [8.7-second demonstration](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module06/task3-play/assets/IMG_2137.mp4)
shows the start display, moving obstacle and game-over transition. It does not
independently prove successful jump input, reset input or 30 seconds of continuous
interaction. The historical COM8/COM9 assignments belong to that test computer.

## Explanation and remaining evidence

The controller sends events while the panel updates the simulation and renders
its state. This decouples input acquisition from the many HUB75 signals. A lost
UART link may leave the display running while button events stop arriving; a real
disconnect trial was not recorded.

A longer uninterrupted demonstration with successful jumps and a reset remains
needed for the official 30-second interaction evidence. No new flash or video was
produced for Felix. The source projects remain in their original repository:
[panel](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/tree/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module06/task3-play/panel-esp32/) and
[controller](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/tree/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module06/task3-play/stick-s3/).

## Five decisions

1. Keep input and rendering on separate controllers.
2. Use newline-delimited UART events and status.
3. Advance simulation on a timer rather than waiting inside animation loops.
4. Preserve low brightness while using a separate panel supply.
5. Record a complete interaction before claiming full installation evidence.

![Mei recorded ready screen](assets/ready-screen.jpeg)

![Mei recorded game-over and handheld score](assets/game-over.jpeg)
