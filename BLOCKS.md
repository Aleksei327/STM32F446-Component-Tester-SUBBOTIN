# How the blocks work

[Русская версия](BLOCKS.ru.md)

This page explains the principle of each block, without the circuit and the component values. All ranges are design targets.

~~~mermaid
flowchart LR
  PSU["External power adapter"] --> PWR["Power supply"]
  PWR --> HV["High-voltage rail, on only during a test"]
  HV --> CH["Three channels"]
  CH --> PROT["Protection and discharge"] --> MAIN["Main connector"]
  CTRL["Controller: control, measurement, calculation"] --> CH
  CTRL --> LC["LC meter"] --> LCC["LC connector"]
  CTRL --> SAT["Inductor saturation and ESR"] --> PULSE["Pulse terminals"]
  CTRL --> UI["Screen and knob"]
  CTRL <--> PC["PC program"]
  CTRL -.-> ADD["Add-on board"]
~~~

## Main connector: three channels

Each of the three terminals is its own programmable voltage source that can both deliver and absorb current. The instrument measures the voltage and the current of every terminal.

The part touches only these three terminals and has no connection to the ground of the instrument. What matters to it is the difference between the terminals, so any terminal can be the gate, the base or the cathode, and reverse polarity needs no negative supply. The firmware tries the combinations, recognises the type of the part and its pins, and then measures its parameters.

With the same three channels the instrument also tests optocouplers and voltage regulators. One channel feeds the input, another acts as the load, and the third holds the common or the adjustment pin.

## Breakdown test

The voltage between the terminals rises smoothly from zero. The ramp stops by itself at whichever comes first: the current reaches its threshold, the power in the part reaches its limit, or the voltage reaches the ceiling chosen by the user. The instrument then takes a short measurement at that point and brings the voltage back down to avoid damaging the part.

## Input protection

While the instrument is waiting, switched off or has just been reset, the terminals are disconnected from the electronics and connected to discharge resistors. A charged capacitor therefore discharges by itself, and the screen shows the remaining voltage. The test starts only when that voltage is close to zero.

During a test the current is limited by the circuit itself, whatever the firmware does. Separate comparators switch the high voltage off if it rises too far.

## Ceramic capacitors: capacitance versus voltage

Many ceramic capacitors lose much of their capacitance under DC voltage: a part marked 10 µF may have less than half of it left in a real circuit.

Two channels apply a DC voltage to the capacitor and add a small sine wave on top. From the AC voltage and the AC current the instrument calculates the capacitance and the losses, then raises the DC voltage by one step and repeats. The rated voltage does not have to be known. The ramp stops when most of the capacitance is gone or when leakage starts to rise.

The result is a curve and a recommended working voltage, which also suits capacitors without any marking.

## Leakage of electrolytic and tantalum capacitors

The capacitor is charged to the voltage set by the user and held there while the instrument draws the current over time. The result is compared with the usual norm for that capacitance and voltage. Afterwards the part is discharged.

## LC meter

The unknown part changes the frequency of an oscillator. The instrument compares the frequency without the part, with a reference capacitor and with the part, and calculates capacitance or inductance from them. It sets the zero before every measurement, which removes slow drift. If a part with high losses stops the oscillation, the instrument says "not measured" instead of showing a false number.

## Inductor saturation

The energy for the pulse is stored in capacitors beforehand, so the power adapter never has to deliver a high current. A switch connects the inductor to this reservoir and the current rises. The instrument records voltage and current at the same time, millions of samples per second.

While the core is not saturated, the current rises evenly. When saturation begins, it rises faster, and the instrument calculates the inductance at every moment. The result is a curve of inductance versus current, with the currents at which it has dropped by 10, 20 and 30 %. The pulse is so short that the inductor hardly warms up. An independent cut-off ends it if the current goes too high.

## ESR of electrolytic capacitors

ESR is the internal resistance of a capacitor. It grows as the part ages, and in a switching power supply it makes the capacitor heat up and increases the ripple.

The measurement uses the same pulse block as inductor saturation. The instrument sends short rectangular current pulses through the capacitor, much like a DC-DC converter does. At the start of a pulse the voltage across the part jumps at once, and this step gives the ESR. Then the voltage rises in a straight line while the capacitor charges. The instrument separates the step from the slope and averages a series of pulses.

The voltage is sensed at the terminals through separate wires, so the resistance of the internal wiring is not added to the result. The test voltage is low by default and never exceeds the rated voltage set by the user. The part is discharged before and after the test. The method suits electrolytic, tantalum and polymer capacitors from about 10 µF.

## Power supply

The instrument runs from an external 12–21 V adapter and does not start if the voltage is outside this range. The high voltage for the channels is generated only during a test and kept just above what the test needs. Afterwards it is discharged.

## Screen and PC program

The screen shows the result, the state of the test and a simple curve. Every test is started by the user, and a STOP button ends it at any time. The PC program will receive all measured points over USB, draw graphs, overlay several parts, help to match pairs and export the data.

## Add-on board, planned

An optional board for what the three channels cannot do: switching times of optocouplers, regulators under pulsed loads of about 1.5 A, and op-amps. The instrument works fully without it.
