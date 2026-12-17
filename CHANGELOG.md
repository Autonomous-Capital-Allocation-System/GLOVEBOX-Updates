# GLOVEBOX changelog

## 1.0.0 (2026-12-16)
First release. Free.
- One AGE knob from a fresh tape to a chewed, melted one, over three machines: CASSETTE, VIDEO, MICRO.
- Cards for wobble (wow, flutter, warble), tape (saturation, squeeze, head bump), noise (hiss, hum), bandwidth,
  damage (dropouts, stereo smear) and TAPE STOP. Every noise is synthesized, nothing is sampled.
- 28 presets in six groups, including four **Pairs** with the same names in NIGHTSHIFT RADIO (radio first, then the tape).
- CHEW: the deck eats the tape (pitch sag, crinkle dropouts, wow surge), then recovers. Hold the button or MIDI note B1 (47), or set the chew length (1/2/4 beats); it lands on the beat.
- DUB: tape generations 1 to 5, each copy of a copy wears a little more.
- WOW SYNC: the wow locks to your tempo (bar, 2 beats, beat).
- Power off = dormant: the deck goes dark and stops using CPU, and flickers back on.
- The VIDEO presets are level-matched to bypass.
- Runs oversampled, 2X by default or HQ 4X from the new footer chip (saved with the project; bounces and exports always use HQ). No aliasing.
- Latency is 13.02 ms at 2X and 13.25 ms in HQ at 48 kHz, reported to the DAW and constant within a mode.
- A light window (one animation loop that sleeps when nothing moves).
