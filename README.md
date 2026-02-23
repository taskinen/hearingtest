# Hearing Test

A browser-based hearing test that generates pure tones across the full audible frequency range.

**Try it live:** [taskinen.github.io/hearingtest](https://taskinen.github.io/hearingtest/)

## Features

- **Frequency range** — 20 Hz to 20 kHz with a logarithmic slider for perceptually even spacing
- **Preset frequencies** — quick-select buttons for standard audiometric frequencies (125 Hz, 250 Hz, 500 Hz, 1 kHz, 2 kHz, 4 kHz, 6 kHz, 8 kHz, 10 kHz, 12 kHz, 14 kHz, 16 kHz, 18 kHz, 20 kHz)
- **Volume control** — adjustable volume, defaults to 30% for safety
- **Mute/unmute** — starts muted by default
- **Blind test** — plays the selected frequency after a random 2–10 second delay for unbiased testing
- **Visual indicator** — pulsing green dot shows when a tone is playing
- **Light/dark mode** — automatically follows your OS preference, with a manual toggle that persists across sessions

## Audio quality

For accurate results, use high-quality speakers or headphones. The app has been tested with studio monitors and MacBook Pro M1 built-in speakers up to 20 kHz, verified with an audio spectrum analyzer.

## Browser compatibility

Chrome, Firefox, and Safari.

## How it works

A single `index.html` file with no external dependencies. Tones are generated using the Web Audio API (`OscillatorNode` through a `GainNode`), with smooth frequency transitions and click-free muting.

## Development

Open `index.html` in a browser. No build tools or server required.

## Deployment

Automatically deployed to GitHub Pages via GitHub Actions on every push to `main`.
