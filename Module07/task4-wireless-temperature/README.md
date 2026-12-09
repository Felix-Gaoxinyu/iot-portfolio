# Module 7 / Connectivity - A temperature on the phone

> Attributed pod/reference record, adapted from [Mei Zhengyong's source report](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task4-wireless-temperature/README.md).
> This page records the available evidence; it does not identify Felix as the operator.
> Felix's individual contribution remains in the module's personal-record section.

## Selected route

The source group used an MH-ET LIVE ESP32 MiniKit as a Wi-Fi access point and HTTP
server. DS18B20 DATA is GPIO4 with 3.3 V supply and the reported 5.03 kohm pull-up.
The phone joins **Module7-ESP32** and opens **http://192.168.4.1/**. Measurements
arrive from `/data` as JSON with `valid`, `temperature` and `sample` fields.

The source uses async 12-bit conversions with at least 750 ms wait. The browser
schedules a new request one second after the last finishes and uses a three-second
timeout. Its displayed update time is phone receipt time, not sensor timestamp.

## Received states

| Test | Source-group observation |
|---|---|
| Sensor unavailable | Sensor-unavailable text while network remained Connected |
| Normal | 27.62 C, sample 26 |
| Phone leaves ESP32 Wi-Fi | No current reading / Connection lost, sample 33 remains visible |
| Phone rejoins | 27.62 C resumes, sample 90 |

The source report identifies a brownout on the earlier board. Changing to the
MiniKit allowed the test to run, but did not isolate a particular board, cable
or supply fault. Sample numbers are page states, not measured throughput or losses.

## Explanation and scope

A valid HTTP response can carry an invalid sensor flag, separating sensor failure
from a request timeout. Repeated polling recovers when the network returns.
The web-server route satisfies the official choice of one route; MQTT is
recommended and ESP-NOW/all-three-routes work is optional.

[Firmware](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task4-wireless-temperature/src/main.cpp) and
[configuration](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong/blob/7d7dc1ae4f00a841a32c438a15211b9b992ad926/Module07/task4-wireless-temperature/platformio.ini) stay in
the source repository. Versions are unpinned; no build or flash is claimed for
Felix. The source also sets GPIO23 LOW, inherited from its setup; this should
not be assumed safe for an unidentified relay. Longer reliability testing and
brownout diagnosis would be useful follow-up, not completed measurements.

![Shared source wireless setup](../reference/partner-20261209/Module07/pictures/task4-hardware-setup.jpg)

![Sensor unavailable while the browser is connected](../reference/partner-20261209/Module07/pictures/task4-sensor-unavailable.jpg)

![Received temperature 27.62 C at sample 26](../reference/partner-20261209/Module07/pictures/task4-temperature-reading.jpg)

![Phone disconnected from the access point](../reference/partner-20261209/Module07/pictures/task4-wifi-disconnected.jpg)

![Reading resumed at sample 90](../reference/partner-20261209/Module07/pictures/task4-wifi-reconnected.jpg)
