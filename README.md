# Door Bell Circuit using NE555 Timer IC

## 1. Aim
To design and implement a door bell circuit using the NE555 Timer IC and generate an audible sound through a buzzer when the switch is pressed.

---

## 2. Introduction
A door bell circuit is an electronic device used to produce a sound signal when a push button is pressed. In this project, the NE555 Timer IC is used as an astable multivibrator to generate a square wave signal. This signal drives a buzzer or speaker, producing a ringing sound.

Door bell circuits are commonly used in homes, offices, schools, and other buildings to alert occupants of a visitor's presence.

---

## 3. Circuit Diagram

### Components Required
- NE555 Timer IC
- Buzzer or Speaker
- Push Button Switch
- 1kΩ Resistor
- 10kΩ Resistor
- 10µF Capacitor
- 0.01µF Capacitor
- 9V Battery
- Breadboard
- Connecting Wires
  
## Diagram

<img width="677" height="517" alt="door bell circuit" src="https://github.com/user-attachments/assets/a53852ec-cae9-4aa2-940d-9f28b4ec5f9b" />

---

## 4. Concepts

### NE555 Timer IC
The NE555 Timer IC is a versatile integrated circuit capable of operating in astable, monostable, and bistable modes.

### Astable Multivibrator
In astable mode, the 555 timer continuously generates square wave pulses. These pulses are used to drive the buzzer and produce sound.

### Frequency Formula

```math
f = \frac{1.44}{(R1 + 2R2) \times C}
```

Where:
- `R1` and `R2` are resistors
- `C` is capacitance

### Working Principle
1. When the push button is pressed, power is supplied to the circuit.
2. The NE555 Timer IC generates a square wave output.
3. The buzzer receives the signal and produces sound.
4. Releasing the switch stops the sound.

---
## Working Model

<img width="1600" height="900" alt="WhatsApp Image 2026-05-30 at 08 15 10" src="https://github.com/user-attachments/assets/265d4268-9808-4d31-8a9b-4385c9ccd21b" />


## 6. Output & Discussions

When the push button was pressed, the buzzer produced a clear ringing sound. The frequency of the sound depended on the values of the resistors and capacitor used in the circuit.

Observations:
- The buzzer sounded only when the switch was pressed.
- The sound frequency could be varied by changing component values.
- The circuit operated reliably with a 9V supply.

---

## 7. Results

The door bell circuit using the NE555 Timer IC was successfully designed and tested. The buzzer generated an audible tone whenever the push button was pressed, demonstrating the practical application of the 555 timer in sound generation circuits.

---

## 8.Applications
- Residential door bells
- Office calling systems
- School notification systems
- Alarm circuits
- Electronic signaling devices

---

## 9.Conclusion

The project successfully demonstrated the design and operation of a door bell circuit using the NE555 Timer IC. The circuit generated a sound signal through a buzzer whenever the push button was pressed, making it suitable for various signaling and alert applications.
