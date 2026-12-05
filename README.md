# 12V Motor Speed Controller

A PWM motor speed controller built around an NE555 timer, designed and simulated in Proteus and built on real hardware. Speed is adjusted with a potentiometer.

![Real build](build-photo1.png)
![Real build](build-photo2.png)

## How it works
The NE555 runs as an astable oscillator and produces a PWM signal. Turning the 100K potentiometer changes the pulse width (duty cycle) while the frequency stays constant, because two diodes steer the capacitor's charge and discharge currents through different parts of the pot. A TIP122 transistor switches the motor with that signal, and a 1N4007 diode across the motor protects the transistor from voltage spikes.

## Components
- NE555 timer
- TIP122 transistor
- 1N4007 diodes x3
- 100K potentiometer
- Resistors, 100nF capacitors
- 12V supply and DC motor 

## Schematic
![Schematic](schematic.png)

## Simulation results
Oscilloscope readings in Proteus at three pot positions:

| Pot position | Duty cycle | Result |
|---|---|---|
| 0% | about 97% | Near full speed |
| 50% | about 50% | Medium speed |
| 100% | about 3% | Nearly off |

![Pot 0%](pot-0.png)
![Pot 50%](pot-50.png)
![Pot 100%](pot-100.png)

Demo video: [motor-speed-controller.mp4](motor-speed-controller.mp4)

## Files
- `12V Motor speed controller.pdsprj`: Proteus project
