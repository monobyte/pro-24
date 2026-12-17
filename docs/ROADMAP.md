# Pro-24 Phased Roadmap

Each phase maps cleanly to one or more OpenSpec changes (`/openspec-propose`) so specifications, designs, and verification stay tight as development progresses on the studio Mac Mini.

---

## Phase 0: Spec Foundation & Buildable Plugin Skeleton
**Goal:** Establish exact Prophet 12 OS 1.4.1 parameter/SysEx specs and a compiling, zero-license-fee C++20 plugin build.
- Download and verify official Prophet 12 manuals (v1.0, Addendum 1.1, OS 1.4.1 Addendum) and map every Layer A/B parameter (ID, NRPN, SysEx byte offset, min/max/default).
- Set up CMake project with:
  - `dsp/` (`libpro24_dsp` static library)
  - `plugin/` (CLAP entry point + `clap-wrapper` exporting **VST3**, **CLAP**, **AUv2**, and **Standalone**)
  - `tests/` (Catch2 / GoogleTest unit test harness)
- Verify a clean test tone loads and passes validation in `pluginval` (VST3) and `auval` (AUv2) on macOS Apple Silicon.

## Phase 1: Studio Hardware Calibration Harness
**Goal:** Capture ground-truth hardware behavior from the studio Prophet 12 via its clean Layer B outputs.
- Build `tools/calibrate/` Python CLI (MIDI/NRPN sender + `sounddevice`/WAV recorder + FFT/transfer-function analyzer).
- Run Captures 1–6 per [`CALIBRATION_PLAN.md`](CALIBRATION_PLAN.md).
- Generate calibrated lookup tables (filter cutoff Hz, envelope/LFO times, FM/AM indices, Hack/Decimate curves, Character & Analog Distortion transfer functions) and band-limited mipmapped tables for all 12 complex waveforms.

## Phase 2: Core Hybrid Voice DSP (`libpro24_dsp`)
**Goal:** High-fidelity, hardware-calibrated per-voice and per-layer audio engine.
- 4 main oscillators + sine sub (classic waves, 3 noise colors, 12 complex waveforms + `Wave Left/Center/Right` Shape Mod, Slop, Glide).
- Cross-modulation ring (`2→1`, `3→2`, `4→3`, `1→4`): Hard Sync, AM, Exponential FM, and OS 1.4.1 Linear FM.
- 5-module Character DSP (`Girth`, `Air`, `Hack`, `Decimate`, `Drive`) with selective oversampling.
- ZDF nonlinear Curtis `PA397` 2/4-pole LPF + ZDF 2-pole resonant HPF + Analog VCA & Pan Spread.
- Per-voice Tuned Feedback loop (fractional delay, pitch tracking, polarity inversion).
- Per-voice 4-tap stereo digital delay (96 taps across 24 voices, tempo sync, per-tap LPF/HPF & pan).
- Per-layer Stereo Analog Distortion (Layer A & Layer B independent).
- 4-voice SIMD batching (`VoiceCluster4`, NEON / AVX2) and CPU benchmarks at 24 active voices.

## Phase 3: Modulation, 24-Voice Allocator & OS 1.4.1 Features
**Goal:** Complete synthesis brain and bi-timbral voice management.
- 4 loopable 5-stage Envelopes (Delay + ADSR) and 4 syncable LFOs (Slew, Phase Offset, Key Reset).
- Full 16-slot Modulation Matrix (26+ sources incl. `Audio Out`; 97+ destinations incl. `Slop`, `Osc All Shape`, `All Delays`).
- 24-voice Voice Allocator supporting Single (24 voices), Stack (12+12), Split (12+12), Multi Mode (independent MIDI channels, 12+12), optional 12-voice Classic cap, and OS 1.4.1 Unison with assignable voice-stacking intervals.
- Arpeggiator (with OS 1.1 scratchpad & OS 1.4.1 MIDI out) and microtonal alternate tuning tables.

## Phase 4: SysEx (`.syx`) Importer & Hardware A/B Matching
**Goal:** Load user-supplied Prophet 12 `.syx` banks and match real hardware patches closely.
- Implement DSI 7-in-8-bit SysEx unpacker/packer (Device ID `0x2A`) for single programs, edit buffers, and full banks.
- Map every OS 1.0 / 1.1 / 1.4.1 parameter cleanly to Pro-24's internal state.
- Run automated A/B spectrogram & waveform comparisons against the studio Prophet 12 across 20–30 diverse factory patches and refine DSP calibration curves until deltas converge.

## Phase 5: Modern DAW-First UI, Packaging & Release
**Goal:** Studio-ready instrument plugin for macOS and Windows.
- Build the modern DAW-first UI exposing all 4 oscillators, Character/Filters/Feedback flow, all 4 delay taps, Envelopes/LFOs, the full 16-row Mod Matrix, Layer A/B controls, `.syx` bank browser, and dual interactive virtual Touch Sliders (Position + Pressure + MPE/CC mapping).
- Profile and optimize 24-voice worst-case CPU load (all oscs + FM + 4-pole self-osc LPF + Tuned Feedback + 96 delay taps).
- Cross-platform CI/CD builds: macOS Universal (`arm64` + `x86_64`) + Windows (`x64`) VST3, CLAP, AUv2, and Standalone installers.
