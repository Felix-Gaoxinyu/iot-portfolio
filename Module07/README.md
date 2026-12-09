# Module 07 — Motors and Sensor-Controlled Motion

## My personal record

**Gao Xinyu (Felix), 50292679 · HSBI Sensors & Actuators, WS 2026/27**

> This page is my personal record. The linked reports and measurements from another student's repository are reference material only; they do not establish that I performed the experiments.

### Learning goals

- Explain how servo, stepper, and DC motors respond to control signals.
- Describe safe motor-driver wiring and the difference between commanded motion and measured motion.
- Test sensor-controlled movement and document repeatability, limits, and evidence.

### My contribution

- **Tasks I personally built or ran:** [add the tasks and date]
- **My role in the shared pod work:** [describe your actual contribution]
- **My own measurements and evidence:** [link your own data, photographs, recordings, and code]
- **Unverified or not yet completed:** [list what still needs testing]

### My reflection

[Write this in your own words after completing or reviewing the work. Include what you learned about actuator control and what you would improve.]


---

## Shared pod and reference record

## From actuator command to connected observation

| Stage | Report | What the record supports |
|---|---|---|
| Motor comparison | [Servo](task1-servo/README.md), [Stepper](task1-stepper/README.md), [DC](task1-dc-motor/README.md) | Mei's commanded motion and qualitative observations; measurement gaps retained |
| State memory | [Task 2](task2-distance-servo/README.md) | Source-group hysteresis and button-override traces |
| Binary actuation | [Task 3](task3-drawer-lock/README.md) | One 500 ms pulse, 5 s cooldown, current display and post-pulse temperatures |
| Communication | [Task 4](task4-wireless-temperature/README.md) | Phone receives 27.62 C; sensor/network failure and reconnection states |

The reports use a decision-and-evidence structure: identify the actual rig,
state what the program commands, then describe what was observed and what was
not measured. This keeps command counts separate from physical angle and a meter
display separate from a validated current peak.

**Remaining physical requirements:** Task 1 measurement gaps and Task 3 continuous
heating/thermal-limit evidence are open in the source record. Servo approx. 4.3 mA
is pending verification; DC 10-50 mA is an observed display range; Stepper 2048/4096
counts are not measured 360-degree rotations. **Stall Current: Not measured.**

- [Control comparison, study notes and task status](study-log.md)
- [Attribution, copied-image hashes and original code links](SOURCES.md)

The source owner confirmed Tasks 2-4 as his group's work. That confirmation does
not supply Felix's individual role, which remains to be completed above.

Documentation adapted with AI assistance from attributed source records. No new
build, flash or experiment was performed. Code and videos stay linked in the
source repository, following this portfolio's Markdown-and-images convention.
