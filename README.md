# Personal Portfolio, Sensors and Actuators (Sensorik und Aktorik)

HSBI, WS 2026/27. Instructor: Ulrich Norbisrath (Ulno).

**Author:** Gao Xinyu (Felix), 50292679 — [@Felix-Gaoxinyu](https://github.com/Felix-Gaoxinyu)

**Pod partner:** Mei Zhengyong, 50279940 — [@SuYLanM](https://github.com/SuYLanM), shared pod
repository: [SuYLanM/-iot-portfolio-mei-zhengyong](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong)

**Team final project repository:** «to fill in» — the 4–6 person project team is not formed yet.

## How this portfolio is organised

The course asks every student for **their own portfolio that declares their own completed tasks**, not
one repository shared by the pod. The lab work in this course was done in pairs, so this repository is
explicit about which part of each module is mine and which part is the pod's shared bench record.

Every module page opens with a section **"My personal record"** containing:

- **My learning goals** — what I wanted to get out of that module, in my own words.
- **My contribution** — what I actually did, stated separately from what my partner did.
- **My reflection** — what I learned, written by me.

After a horizontal rule, the page continues with the **shared pod record** (reports, Arduino sources,
captures and photographs), attributed to its source author. Earlier module imports preserve the
original record; Modules 6 and 7 use adapted summaries with pinned source links and original images.
Nothing in the shared part is presented as my individual measurement unless the module page says so.

> **Status of the personal parts.** The module pages are complete in structure. Facts that only I can
> supply are marked `[to confirm]` rather than pre-filled with a guess — mainly which tasks I ran
> myself versus reviewed, and the dates. The reflections are drafts written from each module's own
> records and still need my own wording. These markers are the one thing still owed before submission.

## Individual contribution at a glance

| Module | Shared pod work (attributed to Mei Zhengyong) | My personal part | Page |
|---|---|---|---|
| 1 — Foundations: electronics, Arduino, measurement | LED, button debounce, potentiometer ADC, LDR and filter sketches with hardware evidence | Goals, contribution and reflection; my part in the bench work is `[to confirm]` | [Module 1](Module01/README.md#my-personal-record) |
| 2 — Buses, I2C and sensor addressing | I2C scanner, register reading, two devices, address conflict, logic-analyser captures | **Pod 4 — CAN bus selection**, named co-author of the CAN profile and co-speaker in the prepared pitch | [Module 2](Module02/README.md#my-personal-record) |
| 3 — Sensor characterization, calibration, uncertainty | LDR and DS18B20 characterization, calibration fits, repeatability, noise and uncertainty budget | Goals, contribution and reflection; peer review of the fits is `[to confirm]` | [Module 3](Module03/README.md#my-personal-record) |
| 4 — Liquid measurement and sensor selection | Conductive and capacitive level, six-axis IMU (Sections 1–3) | Goals and reflection; Sections 4–6 are LudwigMo's material from another pod and stay attributed to him | [Module 4](Module04/README.md#my-personal-record) |
| 5 — LEDs and light as output | PWM fade, RGB `R G B` REPL, 8-pixel WS2812B strip on real hardware | Goals and reflection; which tasks I flashed is `[to confirm]` | [Module 5](Module05/README.md#my-personal-record) |
| 6 — LED matrix and interaction | Attributed matrix power/timing, breathing/sound and runner reports with original images; source and video links retained | Personal participation and reflection remain to confirm | [Module 6](Module06/README.md#my-personal-record) |
| 7 — Motors and connectivity | Attributed motor bench, hysteresis, lock pulse and Wi-Fi phone records, with practical limits retained | Personal contribution remains to confirm; source evidence does not establish individual operation | [Module 7](Module07/README.md#my-personal-record) |
| 0 — Pre-study | — | **Entirely my own work**, retained from my first submission | [Pre-study](pre-study/README.md) |

The pre-study is the one part of this repository that was mine from the start and is unchanged. The
earlier contents of this repository (my own Module 1, Module 2 and Module 5 notes, `Reflections/`,
`Hardware/` and `tools/`) were archived locally and removed, so that the modules above have a single
source of truth instead of two partially overlapping ones.

## Modules

- [Module 1 — Foundations: electronics, Arduino and measurement](Module01/README.md) — LED, button
  debouncing, ADC, LDR, digital filtering, with the reports, sketches and photographs as shared pod
  evidence.
- [Module 2 — Buses, I2C and sensor addressing](Module02/README.md) — pin/divider theory, Pod 4 CAN
  research and pitch, I2C scanning, register reading, two devices on one bus, address conflict, and
  logic-analyser captures.
- [Module 3 — Sensor characterization, calibration and data quality](Module03/README.md) — transfer
  functions, DS18B20 resolution versus accuracy, two-point calibration with held-out validation,
  repeatability, noise filtering and an uncertainty budget at k = 2.
- [Module 4 — Liquid measurement and sensor selection](Module04/README.md) — conductive and capacitive
  level sensing, six-axis IMU, plus attributed partner material on binary detection, sea-state
  classification and a four-tank decision sheet.
- [Module 5 — LEDs and light as output](Module05/README.md) — PWM fade, RGB LED with a serial `R G B`
  REPL, and an 8-pixel WS2812B strip on real hardware.

- [Module 6 — LED matrix, sound and installation](Module06/README.md) — task reports,
  source-linked firmware, partner power measurements and short runner evidence.
- [Module 7 — Motors, control rules and connectivity](Module07/README.md) — motor
  comparison, hysteresis, bounded lock pulse and wireless failure/recovery records.

## Module 0 — Pre-study

[pre-study/README.md](pre-study/README.md) — portfolio setup, Wokwi mini-exercise, VL53L0X and MPR121
datasheet reading, measurement and uncertainty, actuators primer, project abstract, and answers to the
eight Guiding Questions. Written in English, which the course explicitly allows.

## Miscellaneous

- [Hardware in my/our possession](Hardware/README.md) and the
  [photograph index](Hardware/pictures/README.md).
- My personal profile and expectations: [Module 1 — Task 0](Module01/who-am-i.md). The profile answers
  are still open because they have to be my own words, not a template filled in for me.

## Conventions I keep in this repository

Per the course template: documentation is markdown only, the only binaries checked in are images, and
any real code lives in its own repository and is linked from here. No PDFs, office documents or
archives.

Where documents were AI-assisted, the page says so in its own text; the pod records carry that
labelling from the pod repository. Measurements that were not taken are left blank with `TBD` or
`[to confirm]`, never filled with an estimate.
