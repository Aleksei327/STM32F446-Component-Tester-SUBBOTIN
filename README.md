# Component Tester SUBBOTIN

[Русская версия](README.ru.md)

**A new-generation component tester. Original design by Aleksei Subbotin.**

> **All rights reserved, published for viewing only.** See [NOTICE.md](NOTICE.md).

A bench instrument for loose electronic components. It identifies a part and its pins, measures the main parameters, tests breakdown up to 50 V, shows how much capacitance a ceramic capacitor loses under DC voltage, measures the ESR of electrolytic capacitors with current pulses, and finds the saturation current of inductors up to 15 A. It works on its own with a small screen; a PC program draws the detailed graphs.

> **Status (December 2026): design stage, no device has been built yet.** The circuit and the board are designed and pass the design rule checks. All figures here are calculated and have not been confirmed by measurement. There is no firmware yet.

![Board, 3D view](images/view_front.png)

## What it measures

| Module | Measures |
|---|---|
| **Main connector, 3 terminals** | Identification of transistors, diodes, thyristors and their pins; gain, thresholds, forward voltages; breakdown up to 50 V; resistors, large capacitors and inductors |
| **Ceramic capacitors** | Capacitance under DC bias from 0 to 50 V and a recommended working voltage, even for an unmarked part |
| **Electrolytic and tantalum capacitors** | Leakage at a chosen voltage over time; ESR of parts from about 10 µF, down to a few milliohms on large ones |
| **Optocouplers** | Turn-on current, transfer ratio, output breakdown |
| **Voltage regulators** | Fixed, adjustable and negative types, input up to 36 V at low current |
| **LC meter** | Small capacitors from fractions of a pF and small inductors from a few nH |
| **Inductor saturation** | Inductance versus current up to 15 A |
| **Add-on board**, planned | Optocoupler speed, regulators under load, op-amps: offset, speed, bandwidth, noise |

How each block works: [BLOCKS.md](BLOCKS.md).

## What makes it different

- **Any terminal can do anything.** The three terminals are identical programmable voltage sources, so the part can be inserted any way round.
- **Real voltages.** Parts are tested at up to 50 V, not at the 5 V typical of simple testers.
- **Answers, not only numbers.** For an unmarked capacitor: up to which voltage it can be used. For an optocoupler: how much LED current a given load needs.
- **Protection in hardware.** Current and voltage limits do not depend on the firmware, and a part is discharged whenever the instrument is idle or switched off.

## 3D views

![Board from the other side](images/view_back.png)

![Board from above](images/top.png)

![Board from below, the copper side with the SMD parts](images/view_bottom.png)

The schematic, the parts list and the manufacturing files are not published.

## Copyright

© 2026 Aleksei Subbotin. All rights reserved. No license is granted, see [NOTICE.md](NOTICE.md).
