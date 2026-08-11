# soxbrd
A 34 key, split, Round-Robin (square) matrixed, wired keyboard; running PRK software. (funded by Hackclub!!)
* Choc v1 Keys
* Basic Led Backlighting
* Has FlipDots for diplaying the current layer (2x, ie, 2^2 layers)
> Sadly, the Board is not reversible for use as both sides.

## Microcontrollers
* Uses an RP2040-Zero as Main MCU
* Has an Attiny85 as a coprocessor on the passive side (to process Led Backlights and Attiny85)

## Comms 
* Uses an Ethernet port (RJ45) to connect the two halves (ie, The Matrix works across both sides, kinda like a Unibody Split) 
* Has a funny Handwritten 20 Baud protocol for Serial across the MCU and Attiny.
* Features a Transister based H Bridge for driving the Flip Dots (only on the Right Side)   

### The Ethernet Lines
| RJ45 Conductor | Signal / Line | Info |
| --- | --- | --- |
| 1 | Matrix Pin 1 | Charlieplexing line 1 |
| 2 | Matrix Pin 2 | Charlieplexing line 2 |
| 3 | Matrix Pin 3 | Charlieplexing line 3 |
| 4 | Matrix Pin 4 | Charlieplexing line 4 |
| 5 | Matrix Pin 5 | Charlieplexing line 5 |
| 6 | GND | GND for powering the Attiny85, and serves as reference ground |
| 7 | Serial | 20 baud custom serial |
| 8 | VCC | VCC for powering the Attiny85, the FlipDots and the backlights |
