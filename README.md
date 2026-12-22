

# Scope4All: Two-Channel Digital Oscilloscope

A low-cost, two-channel digital oscilloscope built around an **ESP32** and a **320×240 SPI TFT display**. It lets students and hobbyists observe and compare low-voltage signals outside the lab ("Electronics for everyone").

University project for *Microprocessors II*, CEUTEC (Tegucigalpa, Honduras), December 2026.

<img width="1600" height="1204" alt="1" src="https://github.com/user-attachments/assets/be774318-f48e-4bb4-a614-0911509fb429" />

## Demo



https://github.com/user-attachments/assets/d55e04aa-06b7-40c5-afd7-e15ee770db5a



## Features

- Two analog channels shown in real time (ESP32 ADC, GPIO34 and GPIO35)
- Input coupling selector AC / DC, 11:1 resistive attenuator and DC level shift (Vref 1.65 V) so the ESP32 can display AC signals within 0–3.3 V
- Selectable gain (×1, ×2, ×5, ×10) with an LM224N op-amp stage
- Anti-aliasing RC low-pass filter and Schottky clamp diodes to protect the ADC
- Edge trigger with 10 mV hysteresis and sub-sample interpolation, with averaging over several sweeps
- Flicker-free display: the trace is drawn on an off-screen canvas and pushed to the TFT over SPI at 40 MHz
- Rotary encoder (KY-040) read through interrupts; settings are saved to non-volatile memory after 2 s of inactivity
- Status LEDs (run, stop, trigger, overload, gain) by the ESP32
- Powered from a 9–12 V supply through an LM2596 buck regulator

## System overview

```
BNC/SMA input -> AC/GND/DC coupling -> 11:1 attenuator + Vref (1.65 V) -> LM224N gain stage
              -> RC anti-aliasing filter + clamp diodes -> ESP32 ADC -> ILI9341 TFT
                                                           ESP32 GPIO -> status LEDs
```

## Hardware

| Part | Role |
|---|---|
| ESP32 DevKit V1 | Acquisition, processing, display and control |
| TFT 320×240, SPI (ILI9341) | Waveform display |
| LM224N quad op-amp | Reference buffer and gain stage |
| DPDT ON-OFF-ON switch | 	AC / DC input coupling |
| ON-OFF switches | Manual gain selection |
| LM2596 module | 9–12 V to 5 V / 3.3 V supply |
| KY-040 rotary encoder | Menu and scale control |

Input limits: 30 V DC and 12 V AC. There is no galvanic isolation and no mains overvoltage protection, so use it only with low-voltage signals.

## PCB

- Designed in **Altium Designer** for a single-sided board
- Analog, digital and power sections separated, with a **star ground**
- Fabricated by hand: iron-on toner transfer and chemical etching (hydrochloric acid and hydrogen peroxide, done outdoors with gloves and a mask)
- Lessons learned: some power tracks needed marker touch-ups after a weak toner transfer, and the holes were drilled by hand

<img width="1024" height="791" alt="1797891384209-c751f7a8-6834-48b0-a60c-620cbad35c01_1" src="https://github.com/user-attachments/assets/eea7cb19-a0ac-4c51-ae7f-fe4ce2cc1b77" />

<img width="1024" height="791" alt="1797890848593-053df886-bcad-4318-b9e7-6e4f4fcf861a_1" src="https://github.com/user-attachments/assets/5239029a-3010-4cb5-82b8-cc01ebbe798d" />

## Firmware

C/C++ with the Arduino IDE and the Espressif ESP32 core (libraries: Adafruit_GFX, Adafruit_ILI9341, Preferences, and ESP-IDF `adc_continuous` / `adc_cali`).

1. **DMA acquisition and linearization:** a 4,096-entry lookup table (8 KB in RAM), built from the ESP32 factory calibration, converts raw 12-bit readings to millivolts during continuous DMA capture.
2. **Trigger with sub-sample interpolation:** finds the threshold crossing with hysteresis and interpolates where it happened, so each point lands at a sub-pixel position and several sweeps can be averaged.
3. **Rendering and control:** the trace is drawn on a 300×176 8-bit canvas (52.8 KB) and transferred in blocks; the encoder uses interrupt routines with a state machine for debouncing.

## Simulation and testing

- The analog front end was simulated in **Falstad** and **Multisim** to keep the output between 0 and 3.6 V for worst-case inputs (30 V DC and 15 V AC).
- After building the board, continuity was checked before and after soldering, and the +5 V, +3.3 V and Vref (1.65 V) rails were measured.
- Functional tests used sine, square and triangle signals from a function generator between **100 Hz and 10 kHz**. The upper limit of the instrument could not be verified with the equipment available.

<img width="1712" height="914" alt="1" src="https://github.com/user-attachments/assets/2ee0fea2-1835-42ce-a407-60ead4d2652f" />

## Known limitations

- The coupling switch has no ground position: in its center (OFF) position the input floats and acts as an antenna, picking up electromagnetic noise that shows on the display
- The ESP32 ADC is multiplexed, so the two channels are sampled one after the other (the firmware compensates the delay mathematically) and it is non-linear close to 0 V and 3.3 V.
- Bandwidth is limited to low and medium frequencies (about 30–50 kHz) by the anti-aliasing filter and the op-amp slew rate (0.5 V/µs).
- Parts were limited to local stock (LM224N, LM2596, 1N60P), which ruled out external ADCs and fast rail-to-rail op-amps.
## Future improvements

- A true GND position for the input (for example, a 3-position selector that connects the input to ground) to remove the floating-input noise
- Simultaneous sampling of both channels
- 4-layer SMD PCB with a continuous ground plane, industrially fabricated
- Faster rail-to-rail op-amp, and coupling and gain selected from the encoder instead of mechanical switches
- USB-C power instead of the LM2596 module
- More dedicated physical controls

## Cost

About $81.90 in total ($47.31 purchased, the rest from parts already in stock).

## Tools

Altium Designer · Multisim · Falstad · Arduino IDE (ESP32 core)

## Team

Andrés Emilio Raudales Mejía · Noel David Ayala García · Maicon Samuel Padilla Cáceres · Lester Jhossel Escobar Romero
