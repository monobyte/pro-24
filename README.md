# Pro-24

A high-fidelity, 24-voice hybrid polyphonic synthesizer plugin (VST3, CLAP, AUv2, Standalone) inspired by the architecture and sound of the DSI / Sequential Prophet 12 (OS 1.4.1).

## Core Goals

- **Sound Fidelity First:** Faithful modeling of the hybrid digital/analog voice path—SHARC-style digital oscillators (classic + 12 complex morphing waveforms + Sync/AM/Exp & Linear FM), 5-stage Character DSP, nonlinear Curtis 2/4-pole LPF, 2-pole resonant HPF, per-voice Tuned Feedback, per-voice 4-tap stereo delay, and per-layer stereo analog distortion—calibrated directly against real Prophet 12 hardware.
- **24-Voice Polyphony:** Doubles the hardware's 12-voice architecture so bi-timbral modes (Split, Stack, Multi) deliver **12 + 12 full voices** (or 24 voices in Single mode), with an optional 12-voice Classic mode.
- **Factory `.syx` Compatibility:** Clean-room SysEx importer supporting user-supplied Prophet 12 `.syx` program and bank files (including Sequential's official factory soundbank downloads) without bundling copyrighted presets.
- **Zero License Fees to Publish:** Built exclusively on permissive open-source foundations (MIT / Apache-2.0)—no JUCE commercial license, no GPL copyleft obligations, free for open-source or commercial distribution.
- **High Performance:** Decoupled C++20 DSP core (`libpro24_dsp`) architected for 4-voice SIMD batching (Apple Silicon NEON / x86 AVX2) and selective oversampling.

## Tech Stack

| Layer | Technology | License |
| :--- | :--- | :--- |
| Language & Build | C++20 + CMake | — |
| Plugin Core | CLAP SDK | MIT |
| Format Wrappers | `clap-wrapper` + Steinberg VST3 SDK 3.8+ + Apple AudioUnitSDK | MIT / Apache-2.0 |
| Target Formats | VST3, CLAP, AUv2, Standalone | — |
| Target Platforms | macOS (Apple Silicon + Intel), Windows (x64) | — |
| UI Direction | Modern DAW-first layout (all oscillators, filters, 4 delay taps, 16 mod slots clearly visible + dual virtual Touch Sliders) | Permissive |
| Studio Calibration | Python 3 (MIDI/NRPN automation + audio measurement/FFT analysis) | — |

## Planned Repository Layout

```text
pro-24/
├── docs/
│   ├── ARCHITECTURE.md       # Hardware analysis, DSP signal flow, SIMD, SysEx, UI & licensing
│   ├── CALIBRATION_PLAN.md   # Studio measurement protocol using real Prophet 12 (Layer B outs)
│   ├── ROADMAP.md            # Phased delivery plan (Phases 0–5) & OpenSpec workflow
│   └── REFERENCES.md         # Official manuals, SysEx/NRPN specs, SDK links
├── openspec/
│   ├── config.yaml           # OpenSpec project constraints & guidance
│   ├── specs/                # Living system specifications
│   └── changes/              # Active & archived OpenSpec proposals
├── dsp/                      # (Planned) Standalone C++20 DSP engine (libpro24_dsp)
├── plugin/                   # (Planned) CLAP entry point, clap-wrapper targets, SysEx loader
├── ui/                       # (Planned) Modern DAW-first UI + dual virtual Touch Sliders
├── tests/                    # (Planned) DSP unit tests, SIMD benchmarks, SysEx golden tests
└── tools/
    └── calibrate/            # (Planned) Studio hardware MIDI/NRPN capture & analysis scripts
```

## Studio Handoff Quickstart (Next Machine)

1. Clone this repository on the studio Mac Mini:
   ```bash
   git clone https://github.com/monobyte/pro-24.git
   cd pro-24
   ```
2. Review [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md), [`docs/CALIBRATION_PLAN.md`](docs/CALIBRATION_PLAN.md), and [`docs/ROADMAP.md`](docs/ROADMAP.md).
3. Start Phase 0 or Phase 1 with OpenSpec (e.g., `/openspec-propose` for the studio hardware calibration harness or the CMake/CLAP build skeleton).
4. Connect the Prophet 12 via USB/MIDI and route the clean **Layer B stereo outputs** into your audio interface for hardware calibration captures (stored locally in git-ignored `captures/`).
