# False Alarm

A 30-second light story told with one pixel, the on-board NeoPixel of the
Adafruit RP2040 Prop-Maker Feather, written in CircuitPython.

## The story
1. **Calm:** soft blue light slowly breathing in and out
2. **Fire alarm:** sudden fast red and white flashing
3. **Relief:** darkness, a green "all clear", then back to calm

The sequence loops forever.

## How to run
1. Install CircuitPython on the board and add the `neopixel` library to `lib/`.
2. Copy `code.py` to the CIRCUITPY drive.
3. It starts automatically.

## How the 30 seconds add up

| Part | Code | Time |
|---|---|---|
| Calm | 2 breaths, each `fade` in 2.5 s + out 2.5 s | 10 s |
| Alarm | 25 × (red 0.2 s + white 0.2 s) | 10 s |
| Relief | dark 1 s, fade to green 2 s, hold 2 s, green → blue 3 s, blue → off 2 s | 10 s |

`fade()` moves from one colour to another in 50 steps, working out each step
by linear interpolation (`start + (end − start) × t` for t from 0 to 1) and
sleeping `seconds / 50` between steps. The real time is a little longer than
the planned 30 s, because writing to the pixel also takes time.

Brightness is set to 0.3 so the strobe is not painful to look at.
`TODO(you):` was that the reason?

## Credits
NeoPixel setup adapted from Adafruit's guide:
https://learn.adafruit.com/adafruit-rp2040-prop-maker-feather/neopixel

`TODO(you):` if you used AI coding assistants on this, add the line "Built with help from AI coding assistants."
