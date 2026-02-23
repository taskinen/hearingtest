# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file hearing test web app (`index.html`) that generates pure tones using the Web Audio API. No build tools, no frameworks, no dependencies — open directly in a browser.

## Architecture

Everything lives in `index.html` with inline `<style>` and `<script>` sections:

- **Audio engine**: Web Audio API chain: `OscillatorNode → GainNode → destination`. One persistent oscillator, frequency updated via `setTargetAtTime()` for click-free transitions. GainNode handles mute/volume.
- **Frequency mapping**: Slider (0–1000) maps logarithmically to 20–20,000 Hz for perceptually even spacing. See `sliderToFreq()`/`freqToSlider()`.
- **Blind test**: Random delay (2–10s) before playing tone for 2s, managed by `setTimeout` chains with cleanup via `cancelBlindTest()`.

## Development

Open `index.html` in a browser. No server needed. Refresh to test changes.
