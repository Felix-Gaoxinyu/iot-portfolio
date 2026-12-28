# Module 02 — Buses, I2C and Sensor Addressing

## My personal record

**Gao Xinyu (Felix), 50292679 · HSBI Sensors & Actuators, WS 2026/27**

The documents, Arduino sources and captures on this page were produced by **Mei Zhengyong**
([@SuYLanM](https://github.com/SuYLanM)) in our shared pod repository
[SuYLanM/-iot-portfolio-mei-zhengyong](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong).
I keep them here as **shared pod material**: we picked CAN together as Pod 4, so the bus research and
the prepared pitch are genuinely joint work even though the bench captures are Mei's. Everything
after the divider at the end of this section is that shared record, copied unchanged.

Lines marked `[to confirm]` are facts only I can supply.

### My learning goals

1. Explain why I2C needs open-drain lines and pull-ups, and what physically fails when a device holds
   SDA low.
2. Explain how addresses work on a shared bus, what an address conflict is, and how a multiplexer
   changes the topology.
3. Read an I2C scan as a statement about who **acknowledged**, not about who **is present** — and
   explain the difference between a NACK and "no data arrived".
4. Defend the pod's choice of CAN for Pod 4 on technical grounds: differential pair, arbitration,
   error confinement — and say where CAN would be the wrong choice.
5. Explain what a logic analyser adds over `Serial.print`, and what still requires an independent
   timebase before number is trusted as a measurement.

### My contribution

- I am named as co-author on the pod's CAN profile
  ([`bus-can.md`](bus-can.md)) and as co-speaker in the prepared
  classroom pitch — [`can-pitch.md`](can-pitch.md) opens with "we are Mei Zhengyong and Felix, and our
  group selected CAN".
- `[to confirm]` Which parts of `bus-can.md` and the CAN row of the
  [bus comparison](bus-comparison.md) I wrote, and which I reviewed.
- `[to confirm]` Whether I delivered part of the pitch and on what date.
- `[to confirm]` My part in Tasks 4–8 (I2C study, scanner, register reading, two devices, conflict).
- The pod repository leaves `Felix's actual contribution:` open in
  [`evidence/task02-can-test-record.md`](evidence/task02-can-test-record.md) and
  [`evidence/task09-logic-analyzer-record.md`](evidence/task09-logic-analyzer-record.md). I fill those
  in only once I have actually done the step, and not before.

### My reflection

*Draft written from this module's own records. Rewrite it in your own voice before submitting.*

I2C is presented as the easy bus — two wires, a pull-up, done. The scanner evidence is what shows the
trap: five sweeps before and four sweeps after a change on SDA, {0x27} then nothing, 112 NACKs and
zero errors. A NACK is an answer from the bus, and an empty scan is a real result rather than a broken
tool. The same distinction runs through the Task 9 captures: the analyser can be working perfectly
while no sensor ever speaks, so "the instrument is verified" and "the sensor is verified" are two
different claims that I would probably have merged before this module.

For Pod 4 I would defend CAN over I2C for anything with several talkers in a noisy place — the
differential pair and arbitration are exactly what a 100 kHz classroom bench demo hides. But CAN is a
poor fit for a single sensor two centimetres from the MCU, which is where I2C belongs.

`[to confirm]` Add what actually happened in the classroom exchange and one thing I got wrong.

---

*Shared pod record from here on (Mei Zhengyong, copied unchanged).*

---

**Task 9 A stages verified: real CH0 LOW/HIGH and ESP8266-source PWM captures, 10,000 samples each.** [Original .sr files, replay screenshots and checks](evidence/task09-logic-analyzer/README.md). [PWM record and sample-derived measurements](evidence/task09-esp8266-pwm.md) include a new grounded retest; the initial run lacked its dedicated ground wire and is retained as historical evidence; [NACK-only I2C capture](evidence/task09-esp8266-i2c.md) is now verified; sensor ACK/data, independent timebase calibration and the class decision remain Pending; other Module 02 hardware tasks retain their existing status.

[Portfolio home](../README.md) · [Official Module 2](https://github.com/iotempire/iotempire-teaching/blob/main/full-classes/hsbi-sensors-actuators-10d/modules/02-i2c-and-sensor-addressing.md) · [Requirements checklist](task-checklist.md) · [Sources / verification](references.md)

## Group Members

- Mei Zhengyong — GitHub: [@SuYLanM](https://github.com/SuYLanM)
- Felix — GitHub: [@Felix-Gaoxinyu](https://github.com/Felix-Gaoxinyu)

Individual experimental/discussion contributions will be recorded only after they occur. The group has selected **Task 2 — Pod 4: CAN Bus**. **Research Prepared / CAN Hardware Test Pending**; the classroom pitch, sharing and final class instrument choice remain Pending.

## Task Navigation

Status wording applies to the stated scope: **Completed** means an identified evidence/preparation substep, not the entire module; **Prepared / Awaiting hardware** means code/report scaffolds exist without sensor validation; **Pending classroom activity** means actual shared artefacts, discussion or presentation are still missing.


| Task | English document / report framework | Arduino preparation | Current status |
|---|---|---|---|
| 1 Pins and Voltage Divider | [English report](pins-and-dividers.md), [two original photos](evidence/task01-voltage-divider/README.md) | [GPIO35 baseline](code/task01_voltage_divider/README.md), [optional UART](code/task01_uart_loopback/README.md) | Completed: photo integration; probe nodes/resistances and original 5 V divider proof Pending; fixed-resistor code Prepared |
| 2 Pod 4 — CAN Bus | [CAN profile](bus-can.md), [technical notes / comparison](can-technical-notes.md), [2–3 min speech](can-pitch.md), [research log](can-research-log.md) | [A local self-test](code/task02_can_self_test/README.md), [B external CAN](code/task02_can_external/README.md) | **Research Prepared / CAN Hardware Test Pending**; presentation and Discord sharing Pending |
| 3 Class Bus Comparison | [CAN nine-column row, research answers and draft reflection](bus-comparison.md) | — | Prepared: Pod 4 CAN contribution; Pending classroom activity: shared table, actual discussion and student-confirmed reflection |
| 4 / 4a / 4b I2C study | [study-log.md](study-log.md) | [Code index](code/README.md) | Theory Prepared; student/pod validation and sharing Pending |
| 5 I2C Scanning | [Before/after report and raw logs](evidence/README.md#sda-disconnection-comparison--2026-11-02) | [ESP32 / ESP8266 scanner](code/task05_i2c_scanner/README.md) | **Completed — LCD scanning and SDA-disconnection comparison:** five Before sweeps {0x27}; four After sweeps {}, 112 NACK / 0 errors each. SDA-only variant; full sensor/module removal and restoration not performed |
| 6 Library vs Direct Register Reading | [English report / real diagnostic logs](register-reading.md), [Chinese guide](wiring-zh.md#task-6库读取与直接寄存器读取) | [Current-hardware diagnostic](code/task06_current_hardware_diagnostic/README.md), [BME280 library/direct example](code/task06_library_vs_register/README.md) | Completed: both builds, diagnostic upload and three real BUS_BLOCKED rounds; sensor example Prepared / Not Hardware Verified; core sensor measurements/comparison 0/3 verified |
| 7 Two Devices on One Bus | [English report / real dual-target run](two-devices.md#wired-dual-target-hardware-run--2026-11-02), [Chinese guide](wiring-zh.md#task-7两只不同地址传感器共用总线) | [ESP32 master + Wire1](code/task07_two_devices/README.md), [compile-only ESP8266 alternative](code/task07_esp8266_slave/README.md), [separate model tests](code/task07_simulation/README.md) | **LCD+MCU adaptation Hardware Verified:** three real {0x27,0x42} scans, 2 ACK / 110 NACK / 0 errors, both data checks pass; first stale replies rejected, second accepted. Original two-sensor requirement remains unmet |
| 8 Address conflict | [address-conflict.md](address-conflict.md) | [Mux template](code/task08_mux_template/README.md) | Theory Prepared; no physical conflict/fix or simulation claimed |
| 9 A-class instrument preparation | [English decision report](scope-decision.md), [Chinese operation manual](task09-logic-analyzer-guide-zh.md), [build/source audit](task09-analyzer-build.md), [verified LOW/HIGH evidence](evidence/task09-logic-analyzer/README.md), [further records](evidence/task09-logic-analyzer-record.md) | [PWM target](code/task09_pwm_reference/README.md), [ESP8266 PWM source actually used](code/task09_esp8266_pwm_generator/README.md), [I2C capture target](code/task09_i2c_capture_source/README.md), [upstream Core 3 patch](patches/task09-core3-clock-retune.patch) | **Static LOW/HIGH and real ESP8266 PWM capture verified**; [PWM evidence](evidence/task09-esp8266-pwm.md); 1 MHz configured, not calibrated; I2C NACK-only capture verified; sensor ACK/data and class decision Pending |
| 10 Decode waveform | [Optional guide](i2c-decode-guide.md) | Use a verified Task 9 instrument later | **Optional / Not yet tested** |

**Separate extension:** [DS1302 + LCD1602 real hardware report](evidence/ds1302-lcd-extension/README.md) · [Arduino sketch](code/ds1302_lcd_extension/README.md). RTC read-only progression and LCD DDRAM readback verified; visible screen confirmation Pending. This does not complete Task 6 I2C sensor comparison.

The original required English output filenames are retained. Task 2 now uses **bus-can.md** for the group's confirmed CAN selection; the [original generic profile](bus-profile-template.md), [pitch template](bus-pitch.md) and [candidate research](bus-survey-notes.md) remain available. Tasks 1–9 are core activities below the official draft boundary; Task 10 is a stretcher. Prepared documents or compiled stubs do not demonstrate hardware learning goals or instructor grading.

[Task 9 final integrity audit](scope-decision.md#final-integrity-audit--2026-10-28) · [Prepared short classroom explanation](scope-decision.md#short-classroom-explanation--prepared-not-yet-delivered) · [Time and effort: approximately 90 minutes, retrospective estimate](scope-decision.md#time-and-effort--retrospective-estimate). Exact installation-to-first-capture timing is unrecorded; actual classroom demo and final class decision remain Pending.

## Wiring, Code and Evidence

- Task 9 I2C stage: [ESP8266 I2C source and two-board wiring](code/task09_esp8266_i2c_source/README.md), compile/upload PASS; [real NACK capture record](evidence/task09-esp8266-i2c.md). Sensor ACK/data remain Pending. The grounded retest is the official PWM result; the initial run is retained only as historical evidence.
- [Detailed Chinese wiring / safety guide](wiring-zh.md).
- [CAN wiring / module checks](can-wiring.md) · [Blank CAN hardware and classroom record](evidence/task02-can-test-record.md). Local self-test is separate from two-node physical CAN verification.
- [Independent Arduino sketches and English instructions](code/README.md), Tasks 5–7 now support classic ESP32 Dev Module / Core 3.3.12 and WeMos ESP8266 / Core 3.1.2. Task 1 now includes a separate GPIO35 fixed-resistor divider baseline; it does not replace the original 5 V measurement. Default scanner SDA21/SCL22 must be checked against the actual board and sensor modules.
- Unknown sensors/registers/addresses remain disabled placeholders; their templates emit Pending messages, not fabricated values. No third-party sensor library was selected.
- [Evidence register and blank report framework](evidence/README.md) · [Pictures directory](pictures/README.md). Task 9 original LOW/HIGH acquisitions and genuine replay screenshots are now [available](evidence/task09-logic-analyzer/README.md); Task 1 photographs are documented with unconfirmed nodes; Task 5–7 sensor results remain Pending.
- [Original software validation](validation.md) · [Task 9 follow-up build/host validation](task09-analyzer-build.md). Earlier Core 3.3.12 preparation is retained; original firmware also compiled with Core 3.3.7. The user confirmed IDE flashing, and original-firmware LOW/HIGH acquisition was verified without an assistant reflash or applied patch. GPIO22/23 conflicts and pending runtime timing checks remain explicit in the scope record. B-class research is unchanged.

## Next Actual Session

1. Identify board/modules, meter-check voltage/pull-ups/divider and test UART.
2. Review the Pod 4 CAN profile together, rehearse/deliver the actual pitch, record other pods' points and perform real Discord sharing. Inspect CAN modules before the optional supporting hardware demonstrations.
3. Scan one device and changed configurations, then implement library/register adapters for the real sensor.
4. Test two devices, and an address conflict only if suitable hardware is available.
5. Evaluate instruments on separate reviewed boards, compare actual captures, and make the real class decision.
6. Complete personal/pod understanding, neighbouring-pod discussion and real Discord sharing. Optional Task 10 follows working instrumentation.

Existing Module 01, Module 0 and Reflection material remain intact in the pod repository. The original Module 02 template is historical material there, not completed evidence.
