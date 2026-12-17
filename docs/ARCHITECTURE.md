# Pro-24 Architecture & Technical Design

This document captures the hardware analysis of the DSI / Sequential Prophet 12 (OS 1.4.1) and the software architecture for **Pro-24**, a 24-voice hybrid polyphonic synthesizer plugin.

---

## 1. Reference Hardware Architecture & Sonic Fingerprint

The Prophet 12's distinctive sound comes from combining a high-resolution floating-point digital front-end with a per-voice Curtis analog filter/VCA path, a per-voice analog-to-digital feedback loop, per-voice 4-tap delays, and per-layer stereo analog output distortion.

### Hardware Components

| Subsystem | Hardware Component | Sonic Role to Model |
| :--- | :--- | :--- |
| Digital Voice Core | 6× Analog Devices **SHARC `ADSP-21479`** (2 voices per chip) | 4 main oscillators + sine sub, 12 complex single-cycle waveforms with 3-way Shape Mod morphing, Sync/AM/Exp & Linear FM, 5-module digital Character section, Tuned Feedback delay, and per-voice 4-tap stereo delay. |
| Analog LPF & VCA | Curtis **`PA397` / `DSI120`** (evolved `CEM3397` lineage, analog filter/VCA/pan stages only) | Switchable 2-pole / 4-pole resonant low-pass filter (self-oscillates in 4-pole mode). Classic Curtis OTA soft-clipping when driven hard by Character `Drive` and characteristic low-end passband attenuation as resonance rises. |
| Analog HPF | Dedicated 2-pole resonant analog high-pass filter per voice | In series immediately after the LPF; dedicated cutoff, resonance, and key tracking; calibrated *not* to self-oscillate. |
| Tuned Feedback | Per-voice VCA output → ADC → SHARC tuned delay → pre-Character mix | Audio-rate feedback loop around the analog filter/VCA; pitch-trackable (self-oscillates up to ~C4) with positive/negative polarity for Karplus-Strong, reedy, metallic, and chaotic timbres. |
| Layer Distortion | 2× stereo analog distortion circuits (Layer A and Layer B) | Post-voice-summing per-layer analog clipping/saturation, allowing independent grit for Split and Stack patches. |

### Per-Voice & Per-Layer Signal Flow

```text
Per Voice (x24 default; optional x12 Classic mode)
====================================================================================
[Digital Front-End]                             [Analog Voice Model]

  Osc 1 (<-2) ──┐
  Osc 2 (<-3) ──┼─► Mix ─(+)─► Character DSP ──► Curtis 2/4-Pole ZDF LPF
  Osc 3 (<-4) ──┤         ▲    • Girth                  │
  Osc 4 (<-1) ──┤         │    • Air                    ▼
  Sub Osc (Sine)┘         │    • Hack (bits)      2-Pole Resonant ZDF HPF
                          │    • Decimate (SR)          │
  [Cross-Mod Ring:        │    • Drive (sat)            ▼
   Sync, AM, Exp/Lin FM]  │                       Analog VCA ──► Pan Spread
                          │                             │             │
                          │                             ▼             │
                          └── Tuned Feedback ◄──────────┘             │
                              (per-voice tuned delay,   │             │
                               polarity invert)         ▼             │
                                               4-Tap Stereo Delay     │
                                               (per voice, LPF/HPF)   │
                                                        │             │
========================================================▼=============▼=============
Per Layer (Layer A: up to 12/24 voices | Layer B: up to 12/24 voices)
                                       Voice Sum (Dry + Delay) ──► Stereo Analog
                                                                   Distortion ──► Out
```

---

## 2. Synthesis Feature Baseline (OS 1.4.1)

Pro-24 targets full parity with **Prophet 12 OS 1.4.1** (backwards-compatible with OS 1.0 and 1.1 patches):

### Oscillators (Per Voice)
- **4 Main Oscillators + 1 Sine Sub-Oscillator** (1 octave below Osc 1).
- **Classic Waveforms:** Sawtooth, Pulse (Square), Triangle, Sine.
- **Noise:** Red (Brown), White, Violet.
- **12 Complex Single-Cycle Waveforms:** `Tines`, `Mellow`, `Church`, `Muted`, `Nasal`, `Boing`, `Gothic`, `Ahhh`, `Shrill`, `Ohhhh`, `Buzzzz`, `Meh`.
- **Shape Mod (`-64..+63`):**
  - Classic waves: Saw symmetry/slope, Pulse PWM, Triangle peak shift, Sine (`< 0` blends octave-up sine; `> 0` clips/saturates).
  - Complex waves: 3-way smooth crossfade between `Wave Left` (`-64`), `Primary` (`0`), and `Wave Right` (`+63`).
- **Cross-Modulation Ring:** Fixed directional modulation (`Osc 2 → 1`, `Osc 3 → 2`, `Osc 4 → 3`, wrapping `1 → 4`) for **Hard Sync**, **AM**, **Exponential FM**, and **Linear FM** (OS 1.4.1).
- **Slop:** Per-voice analog pitch instability (also available as a mod destination per OS 1.4.1).
- **Per-Oscillator Glide:** Rate/Time modes, per-oscillator enable.

### Character Section (Digital, Pre-Filter)
- **Girth:** Low-frequency enhancer / harmonic bass weight.
- **Air:** High-frequency shelf / harmonic exciter.
- **Hack:** Bit-depth reduction / quantization grit.
- **Decimate:** Sample-rate reduction (zero-order-hold aliasing).
- **Drive:** Pre-filter soft-clipping / tape-style saturation.

### Filters, VCA, Feedback, Delay & Distortion
- **Curtis LPF:** Switchable 2-pole (12 dB/oct) / 4-pole (24 dB/oct), Cutoff, Resonance (self-oscillates in 4-pole), Key Tracking, Dedicated Env 1 Amount & Velocity.
- **Analog HPF:** 2-pole (12 dB/oct) resonant high-pass, Cutoff, Resonance (non-self-oscillating), Key Tracking.
- **Analog VCA:** Dedicated Env 2 (with velocity), Initial VCA Level, Voice Volume, Stereo Pan Spread.
- **Tuned Feedback (Per Voice):** Amount (bipolar/invertible polarity) and Tuning, tapping VCA output back into pre-Character oscillator sum.
- **4-Tap Stereo Delay (Per Voice):** 4 independent delay lines per voice (96 delay lines at 24 voices), up to 1.0 s per tap, free or clock-synced subdivisions, independent Amount, Feedback, Pan, and feedback-path LPF & HPF.
- **Stereo Analog Distortion (Per Layer):** Independent `0..127` analog overdrive for Layer A and Layer B.

### Modulation, Bi-Timbrality & Performance
- **4 Loopable 5-Stage Envelopes:** Delay, Attack, Decay, Sustain, Release (Env 1 → LPF, Env 2 → VCA, Env 3 & 4 → assignable Aux).
- **4 Syncable LFOs:** Multiple shapes, clock sync, Slew, Phase Offset, Key Reset.
- **16-Slot Modulation Matrix:** 26+ sources (including `Audio Out` from OS 1.1, Touch Sliders 1 & 2 Position/Pressure, Velocity, Aftertouch, Mod Wheel, Pitch Bend, Key Track, Env 1–4, LFO 1–4, Noise, DC) and 97+ destinations (including `Slop`, `Osc All Shape`, and `All Delays` from OS 1.4.1).
- **Bi-Timbral Modes (Layer A + Layer B):** Single, Stack, Split (configurable split point), and Multi Mode (separate MIDI channels, OS 1.1).
- **Polyphony:** 24 voices default (**12 + 12** in Stack/Split/Multi, or **24** in Single), plus toggleable **12-voice Classic** cap.
- **Performance Extras:** Arpeggiator (with OS 1.1 scratchpad & OS 1.4.1 MIDI out), Unison with assignable voice-stacking intervals (OS 1.4.1), Alternate microtonal tunings (OS 1.4.1), and dual virtual Pressure + Position Touch Sliders (mappable via UI, MIDI CC, and MPE).

---

## 3. Software Architecture & Performance Strategy

### Layered Modularity

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ Plugin Wrapper Layer (CLAP native -> clap-wrapper -> VST3 / AUv2 / App) │
│ • Host parameter sync, MIDI/MPE/CLAP poly-mod, state save/restore       │
│ • SysEx (.syx) bank/program importer & NRPN mapper                      │
├────────────────────────────────────┬────────────────────────────────────┤
│ Modern DAW-First UI                │ Calibration & Offline Test Harness │
│ • Lock-free atomics / ring buffers │ • Python/CLI driver calling DSP    │
│ • Zero audio-thread locks/allocs   │ • Automated A/B spectrogram diffs  │
├────────────────────────────────────┴────────────────────────────────────┤
│ libpro24_dsp (Pure C++20 Static Library — Zero Plugin/UI Dependencies)  │
│ • VoiceAllocator (24/12 voices, Layer A/B Split/Stack/Multi/Unison)     │
│ • VoiceCluster4 (4-voice SIMD SoA processing: NEON / AVX2)              │
│ • Calibrated LUTs & mipmapped band-limited complex wavetables           │
└─────────────────────────────────────────────────────────────────────────┘
```

### DSP Engineering Principles

1. **Zero-Allocation Real-Time Audio Thread:** All 24 voices, 96 delay buffers (pre-allocated for up to 1.0 s at max supported sample rate, e.g., 192 kHz), wavetables, and modulation routing tables are pre-allocated on `prepare()`. No heap allocations, mutexes, or I/O in `process()`.
2. **4-Voice SIMD Batching (`VoiceCluster4`):** 24 voices map cleanly to **6 SIMD clusters of 4 voices** (`float32x4` on Apple Silicon NEON; `__m128`/`__m256` on x86 SSE/AVX2). Structure-of-Arrays (SoA) voice state keeps L1/L2 cache pressure low even with all 24 voices sounding.
3. **Selective Oversampling (Fidelity vs. CPU Balance):**
   - **2×–4× Oversampled:** Hard Sync, Exponential/Linear FM, Character `Drive`, Curtis ZDF 4-pole LPF (nonlinear OTA stages), ZDF 2-pole HPF, and Per-Layer Analog Distortion (with steep minimum-phase/polyphase half-band IIR filters for low latency).
   - **Nominal DSP Rate (~48/96 kHz):** Character `Hack` and `Decimate` intentionally generate quantization/aliasing artifacts and must *not* be anti-aliased away.
   - **Band-Limited Mipmapped Tables:** All 12 complex waveforms are stored as Fourier-band-limited octave mipmaps (eliminating high-note aliasing without excessive oversampling).
4. **Nonlinear Filter Modeling:**
   - **Curtis PA397 LPF:** Topology-Preserving Transform / Zero-Delay Feedback (TPT/ZDF) 4-pole OTA cascade with per-stage hyperbolic tangent saturation (`tanh` or calibrated Padé/piecewise approximation), exact 2-pole output tap, resonance feedback gain compensation tuned to hardware measurements, and controlled self-oscillation.
   - **2-Pole HPF:** TPT/ZDF 2-pole State-Variable / OTA high-pass calibrated to hardware Q ceiling (no self-oscillation).
5. **Sample-Accurate Tuned Feedback:** Runs inside the per-voice oversampled/fractional-delay loop using Thiran allpass or Lagrange fractional interpolation so self-oscillation tracks pitch accurately up to ~C4.

---

## 4. SysEx (`.syx`) Compatibility & Factory Bank Loading

- **Protocol:** Prophet 12 SysEx uses DSI's **7-in-8-bit packed byte encoding** (7 data bytes preceded by 1 MSB-packer byte) with Sequential Manufacturer ID `0x01` and Prophet 12 Device ID `0x2A`.
- **Dual-Layer Mapping:** Every program stores Layer A and Layer B parameter sets (corresponding to the NRPN table where Layer B is offset by `+512`).
- **Importers:**
  - Single Program Dump & Edit Buffer Dump (`.syx`)
  - Full Bank Dump (`.syx`, e.g., Factory Banks F1–F4 / User Banks U1–U4)
  - Real-time NRPN / CC reception for studio testing and external hardware control
- **IP & Distribution Policy:** Pro-24 ships **only original presets** and provides a clean user-facing **Import `.syx` Bank/Patch** dialog so users can load their own patches or Sequential's publicly downloadable factory `.syx` banks from disk.

---

## 5. UI Direction (Modern DAW-First Layout)

Rather than replicating hardware menu-diving on a tiny OLED screen, Pro-24 uses a **modern DAW-first interface** optimized for immediate visibility and fast sound design while retaining the Prophet 12's iconic performance tools:

- **Top Header Bar:** Patch browser, `.syx` import button, Layer A / Layer B selector & Split/Stack/Multi toggle, Polyphony mode (`24` / `12 Classic`), Unison/Arp quick toggles, CPU & voice meter.
- **Main Synthesis Workspace (Zero Menu-Diving):**
  - **Oscillators Panel:** All 4 oscillators + Sub visible simultaneously, with waveform picker, `Wave Left / Center / Right` visualizers, `Shape Mod`, `Slop`, and interactive visual **Cross-Mod Ring** (Sync / AM / Exp & Lin FM).
  - **Character + Filters + Feedback Panel:** Inline signal-flow strip showing `Girth/Air/Hack/Decimate/Drive` → `Curtis 2/4-Pole LPF` → `2-Pole HPF` → `VCA/Pan` → `Tuned Feedback` → `Layer Analog Distortion` with live frequency/clipping feedback.
  - **4-Tap Stereo Delay Matrix:** All 4 taps visible side-by-side with sync/time, amount, feedback, pan, and LPF/HPF controls.
  - **Modulation Workspace:** All 4 loopable 5-stage Envelopes (with interactive curve display), all 4 LFOs, and a full **16-row Modulation Matrix** table with click-to-assign routing.
- **Persistent Performance Strip:** Dual interactive **Virtual Touch Sliders 1 & 2** (Position + Pressure with hold/latch and MIDI CC / MPE mapping) plus Pitch/Mod wheels.
- **Implementation:** Clean separation via lock-free parameter/meter bridges; candidate UI toolkits (all permissive/zero-fee) to finalize in Phase 5 include native GPU vector rendering (e.g., Skia / NanoVG / Visage) or an embedded native WebView (`choc` / WKWebView / WebView2).

---

## 6. Licensing & Publishing Compliance

Every dependency in Pro-24 must be **permissively licensed (MIT, BSD, ISC, zlib, Apache-2.0, BSL-1.0)** so the plugin can be published commercially or open-source with **$0 in licensing fees**:

- **CLAP SDK:** MIT
- **`clap-wrapper`:** MIT
- **Steinberg VST3 SDK (v3.8.0+):** MIT (transitioned October 2025)
- **Apple AudioUnitSDK (for AUv2):** Apache-2.0
- **Disallowed:** JUCE (GPLv3 / commercial fee), GPL/LGPL DSP libraries, proprietary SDKs requiring royalties, Sequential trademarks or bundled copyrighted `.syx` banks.
