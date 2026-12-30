# Module 6 - Review notes and evidence plan

These are AI-assisted technical review notes from the attributed pod/reference
records, not a personal reflection or an invented record of Felix's participation.

## What connects the tasks

The matrix is a scanned output device: the framebuffer is only part of the
system, alongside timing, current and power wiring. Breathing adds a scheduled
change in output, while microphone and tilt data introduce a parameter link.
The runner adds state and event-driven input. Each layer needs its own test;
receiving a UART value does not establish a visible response.

## Evidence checklist

| Question | Current source evidence | Required follow-up |
|---|---|---|
| Is the pattern correctly addressed? | Partner photos and clock-phase correction | Record Felix's own wiring and result if claimed |
| Is the brightness ceiling measured? | Partner voltage/current table | Measure the actual rig; do not reuse another panel's maximum |
| Does sound affect the output? | Partner demonstration and source | Own trial or explicit shared contribution |
| Does tilt change the panel colour? | H messages only; redraw absent | Implement/verify the final pixel path |
| Is there a complete interaction demo? | Mei's 8.7 s runner video | 30 s with jumps/reset and identified operator contribution |

## Next-hour priorities

Keep the tested GPIO and low game brightness. Fix hue-triggered redraw before
claiming tilt control, then record a continuous interaction demonstration. Add
measurement conditions rather than inferring current or stability from a photograph.
Felix should complete the contribution and reflection sections only from his own
experience. See [source attribution](SOURCES.md).
