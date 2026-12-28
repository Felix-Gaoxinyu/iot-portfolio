# Module 01 — Hardware Experiments

## My personal record

**Gao Xinyu (Felix), 50292679 · HSBI Sensors & Actuators, WS 2026/27**

The reports, Arduino sources and photographs on this page were produced by **Mei Zhengyong**
([@SuYLanM](https://github.com/SuYLanM)) in our shared pod repository
[SuYLanM/-iot-portfolio-mei-zhengyong](https://github.com/SuYLanM/-iot-portfolio-mei-zhengyong).
I keep them here as **shared pod material** so that my own portfolio refers to the same bench data
instead of inventing a second set of photographs. Everything after the divider at the end of this
section is that shared record, copied unchanged.

Lines marked `[to confirm]` are facts only I can supply. They are deliberately left open rather than
pre-filled with an assumption.

### My learning goals

1. Say in my own words what each link of the chain does for the four experiments on this page: a GPIO
   output, a pulled-up GPIO input, an ADC input, and a resistor divider feeding that ADC.
2. Convert a raw ADC code to volts at 10 bit and at 12 bit, and state which part of that number is a
   model assumption (assumed 3.3 V rail, assumed full-scale code) rather than something measured.
3. Explain why the series resistor in the LED circuit is not optional, and what changes in the current
   if the LED is driven straight from a pin.
4. Recognise real contact bounce in the debounce counters, and explain what a 30 ms stability window
   fixes and what it hides.
5. Separate qualitative sensor evidence (brighter / darker) from quantitative evidence (a calibrated
   value with an uncertainty), and say which of the two this module's LDR evidence actually is.

### My contribution

The pod repository lists me as the second group member but leaves a `Felix's actual contribution:`
field open in its Module 02 records, so it never states what I did. I therefore record my part
explicitly here instead of implying authorship of the whole module:

- `[to confirm]` Which of Tasks 1–5 I wired and ran myself, and on which date.
- `[to confirm]` Which reports I checked against the photographs myself, versus only read.
- My confirmed individual work in this pod is the **Module 02 / Pod 4 — CAN** preparation, documented
  in [Module 02](../Module02/README.md#my-personal-record).
- `[to confirm]` Anything else I contributed: an extra measurement, a correction, or a question that
  changed how a task was done.

### My reflection

*Draft written from this module's own records. Rewrite it in your own voice before submitting — the
reflection has to be yours.*

The ADC task changed how I read a sensor value. Seeing 0–1023 and 0–4095 for the same potentiometer
makes the resolution obvious, but the report is careful that the voltage column is an ideal model
while the millivolt column comes from the ESP32 API, not from a multimeter. So a finer code step is
not the same as a better measurement, and I now ask which link of the chain a number came from before
I trust it.

The debounce counters made a second point a diagram would have hidden: 93 raw presses against 39
accepted ones shows the bounce in the numbers. The 30 ms window does not make the button clean, it
defines which edges the program agrees to believe — the time constant is a design decision, not a
cleanup step.

`[to confirm]` Add one thing that surprised me in the lab and one thing I would do differently.

---

*Shared pod record from here on (Mei Zhengyong, copied unchanged).*

---

**Mei Zhengyong · HSBI Sensors & Actuators**
[Portfolio home](../README.md) · [Hardware image index](../Hardware/pictures/README.md)

The reports below document real ESP32 demonstrations. Their limitations remain part of the evidence; no instructor grade or complete module pass is claimed. Task numbers follow the portfolio reports. Button work retains its original Task 1 source filename and also supports the workbook's basic-electronics goal. The workbook's separate serial/plot/timing task remains pending.

## Group Members

- Mei Zhengyong — GitHub: [@SuYLanM](https://github.com/SuYLanM)
- Felix — GitHub: [@Felix-Gaoxinyu](https://github.com/Felix-Gaoxinyu)

## Task 1 — LED Blinking

**Status:** Core GPIO/LED demonstration documented; remaining quantitative checks are TODO.

[English report](evidence/Task01_LED_Blink.md) · [Arduino source](code/task01_led_blink/task01_led_blink.ino) · [Run instructions](code/task01_led_blink/README.md) · [Follow-up record](records/task01-electronics.md)

Hardware evidence: [Wiring / illuminated LED](../Hardware/pictures/esp32-led-hardware.jpg) · [500 ms commanded-state serial output](../Hardware/pictures/esp32-led-serial-output.png)

GPIO18 commands alternate every 500 ms; a green LED is illuminated in the photograph. The report identifies a 10 kΩ resistor by colour bands, not a meter measurement. TODO: verify resistor/current, actual LED forward voltage and complete optical blink timing.

## Task 2 — Button Debouncing

**Status:** Core button/debounce demonstration documented; remaining quantitative checks are TODO.

[English report](evidence/Task02_Button_Debounce.md) · [Arduino source](code/task01_button_debounce/task01_button_debounce.ino) · [Run instructions](code/task01_button_debounce/README.md) · [Follow-up record](records/task02-button.md)

Hardware evidence: [Wiring](../Hardware/pictures/esp32-button-wiring.jpg) · [Snapshot A: 93 / 39 / 19](../Hardware/pictures/esp32-button-released-presses19.png) · [Snapshot B: 171 / 79 / 39](../Hardware/pictures/esp32-button-debounce-presses39.png)

GPIO27 uses INPUT_PULLUP; GPIO18 drives the external LED. The unchanged sketch accepts a new state after 30 ms of stability. Screenshots preserve raw/debounced/press counters 93/39/19 and 171/79/39. TODO: controlled manual press counting, electrical checks and measured debounce timing. No strict one-physical-press/one-count result is claimed.

## Task 3 — Potentiometer ADC

**Status:** Real 10-bit / 12-bit endpoints documented; remaining quantitative checks are TODO.

[English report](evidence/Task03_ADC.md) · [Arduino source](code/task03_adc/task03_adc.ino) · [Run instructions](code/task03_adc/README.md) · [Follow-up record](records/task03-adc.md)

Hardware evidence: [Wiring](../Hardware/pictures/esp32-adc-wiring.jpg) · [10-bit minimum](../Hardware/pictures/esp32-adc-10bit-min.png) · [10-bit maximum](../Hardware/pictures/esp32-adc-10bit-max.png) · [12-bit minimum](../Hardware/pictures/esp32-adc-12bit-min.png) · [12-bit maximum](../Hardware/pictures/esp32-adc-12bit-max.png)

Endpoint screenshots document 0–1023 at 10 bits and 0–4095 at 12 bits. Ideal model voltage and API millivolts are not independent DMM measurements. The sketch defaults to 12 bits; repeat with ADC_BITS=10 as described in its instructions. TODO: complete sweep/plot, intermediate positions, independently resolvable voltage steps and DMM checks.

## Task 4 — LDR Light Sensor

**Status:** Qualitative hardware light response documented; remaining quantitative checks are TODO.

[English report](evidence/Task04_LDR.md) · [Arduino source](code/task04_ldr/task04_ldr.ino) · [Run instructions](code/task04_ldr/README.md) · [Follow-up record](records/task04-ldr.md)

Hardware evidence: [Wiring](../Hardware/pictures/esp32-ldr-wiring.jpg) · [Ambient](../Hardware/pictures/esp32-ldr-ambient.png) · [Brighter](../Hardware/pictures/esp32-ldr-illuminated.png) · [Covered](../Hardware/pictures/esp32-ldr-covered.png)

The real ambient/brighter/covered screenshots support qualitative response. Nominal 3.3 V and 10 kΩ assumptions produce resistance estimates; -1 is an invalid marker, not a measured negative resistance. TODO: actual supply/resistor measurements, controlled repeatability, uncertainty and settling time.

## Task 5 — Digital Filtering

**Pending / Not hardware tested.** [Arduino source](code/task05_filters/task05_filters.ino) · [Instructions](code/task05_filters/README.md) · [Blank experiment record](records/task05-filters.md). No hardware report or filter performance result is claimed. Use one real LDR/potentiometer stream for all filters, compare MA5/10/20, median and validity gating, and record actual delay. Keep optional synthetic spikes clearly separate.

## Serial Tools and Timing — Pending Follow-up

[Basic serial test](evidence/serial-test.md) documents ESP32 Dev Module, COM3 and 115200 baud. The [serial/timing sketch](code/task02_serial_timing/task02_serial_timing.ino), [instructions](code/task02_serial_timing/README.md) and [blank timing record](records/task02-serial.md) are prepared. A signal plot and controlled delay/millis/printing-overhead comparisons remain TODO.

## Pre-study and Preparation

| Item | Entry | Status |
|---|---|---|
| Module 0 | [My pre-study](../pre-study/README.md) | My own preparation, written before the pod work; simulation is labelled separately |
| Task 0 | [Profile / Task Pod](who-am-i.md) | TODO personal answers and real agreement |
| Task A | [Theory study log](study-log.md) | AI-assisted draft; student review and verification pending |
| Task B | [Pod discussion section](study-log.md#agreed-learning-pod-discussion) | TODO actual discussion, agreed points and sharing |
| Task 6 | [VL53L0X signal chain](task06-chain.md) | Literature-based draft; no sensor build claimed |
| Task 7 / stretch tasks | [ADC follow-up](records/task03-adc.md) | Optional; not demonstrated |
| Reflection | [My reflection](#my-reflection) | Written by me, above on this page |
| Module 02 | [Module entry](../Module02/README.md) | Pending |

## Running the Arduino Examples

Open one same-name sketch folder at a time. Target: classic ESP32 / **ESP32 Dev Module**, Espressif Core **3.3.12**; serial 115200 baud (COM3 was used in the supplied evidence). No third-party libraries are required. Confirm physical pins and components before rewiring. The source filenames are intentionally preserved.

[Code index](code/README.md) · [Validation record](validation.md). Blank tables mean unmeasured, never zero. Reports distinguish commanded GPIO states, ideal calculations, API estimates and independent measurements.
