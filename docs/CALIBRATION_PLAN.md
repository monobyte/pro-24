# Studio Hardware Calibration Plan (Prophet 12 → Pro-24)

Because we have access to a real Sequential / DSI Prophet 12 in the studio, Pro-24 will be **hardware-calibrated** rather than tuned by ear alone.

---

## 1. Studio Hardware Setup (Clean Audio Path)

The reference Prophet 12 occasionally exhibits static noise on the Main (Layer A) stereo outputs, while the independent **Layer B outputs** are clean.

### Recommended Capture Routing (PreSonus Quantum 2626 via Thunderbolt 4)
1. **Audio Connection:** Connect **Prophet 12 Output B (Left & Right, unbalanced ¼" TS)** to the **PreSonus Quantum 2626 rear-panel Line Returns 1 & 2**.
   - On the Prophet 12, inserting cables into the Layer B outputs isolates Layer B's audio from the Main Output A jacks/relays.
   - Using the Quantum 2626's **rear-panel Line Returns 1 & 2** bypasses the XMAX mic preamps completely and feeds straight into the ADC converters. *(If those are occupied, front combo **Line inputs 3 & 4** with matched gain are the best alternative.)*
2. **Sample Rate & Bit Depth:**
   - **Main Calibration Suite:** **`96 kHz / 24-bit`** uncompressed PCM WAV (mono for pre-pan single-voice tests; stereo for Pan Spread, 4-Tap Delay, and Layer Analog Distortion tests). Gives a 48 kHz Nyquist ceiling with zero audible-band ADC filter droop, ~2,935 samples/cycle at `C1`, and avoids the ultrasonic delta-sigma noise-shaping rise above ~50 kHz seen at 192 kHz.
   - **Optional Diagnostic Pass:** **`192 kHz / 24-bit`** for 2–3 short clips (raw Sawtooth, `Decimate`, and `Analog Distortion`) to directly observe the Prophet 12's internal SHARC DAC sample rate and reconstruction filter cutoff in the spectrogram.
3. **Gain Staging & Hardware Prep:**
   - **Warm-Up & Calibrate:** Let the Prophet 12 warm up for **15–20 minutes**, then run its built-in analog calibration (`Global → Calibrate`) before recording so Curtis filter tracking and voice levels are stable.
   - **Fixed Master Volume & Headroom:** Set the Prophet 12 Master Volume to a fixed, repeatable mark (e.g., ~75%) and do not touch it during a session. Aim for a single raw oscillator (Init patch) to peak at **-15 to -18 dBFS** on the Quantum 2626 meters so `Girth`, `Drive`, high `Resonance`, and `Layer Analog Distortion` never clip the ADC.
   - **Record Completely Dry:** No DAW plugins, normalization, or dithering—preserving exact relative amplitude changes (such as Curtis resonance bass-drop and analog saturation compression) is critical.
4. **MIDI:** Connect Prophet 12 via **USB MIDI** (or 5-pin DIN MIDI) to the studio Mac Mini.
   - Enable **MIDI Param Send/Receive = NRPN** and **SysEx = On** in Global settings.
   - All calibration scripts will send parameters to **Layer B** (NRPN offset `+512` or Multi Mode Channel 2) so audio always emerges cleanly from Output B.
5. **Storage:** Save all raw recordings locally under `captures/` (git-ignored) and commit only derived mathematical parameters, calibration JSON curves, and synthesized/Fourier wavetable coefficients.

---

## 2. Measurement Suite (`tools/calibrate/`)

Each capture script initializes a clean **Init Patch on Layer B** (LPF Cutoff `164`, LPF Res `0`, HPF Cutoff `0`, HPF Res `0`, Character all `0`, Distortion `0`, Feedback `0`, Delays off, Slop `0`, Pan Center, VCA full sustain) and sweeps one subsystem at a time:

### Capture 1: The 12 Complex Waveforms & Shape Mod
- **Goal:** Extract exact harmonic spectra, phase relationships, and band-limiting behavior of all 12 complex waveforms (`Tines`, `Mellow`, `Church`, `Muted`, `Nasal`, `Boing`, `Gothic`, `Ahhh`, `Shrill`, `Ohhhh`, `Buzzzz`, `Meh`).
- **Protocol:**
  - Record each waveform soloed at `C1`, `C2`, `C4`, and `C6` (2 seconds each) to verify fundamental spectrum and high-note mipmap roll-off.
  - Record `Shape Mod` sweeps (`-64, -32, 0, +32, +63`) across pairs of complex waveforms (`Wave Left` / `Primary` / `Wave Right`) to determine exact crossfade law (linear vs. equal-power) and phase alignment.
- **Output:** Band-limited harmonic tables / mipmap generator specs for `libpro24_dsp`.

### Capture 2: Classic Waveforms & Shape Mod
- **Goal:** Verify exact behavior of Saw, Pulse, Triangle, and Sine under `Shape Mod` (`-64..+63`) and Sub-Oscillator relative amplitude/phase.
- **Protocol:**
  - Stepped `Shape Mod` captures (`-64, -48, -32, -16, 0, +16, +32, +48, +63`) at `C2` for all 4 classic waves.
  - Specifically measure: Pulse min/max duty cycle, Sine `< 0` octave-up blend curve, Sine `> 0` clipping waveshaper, and Saw/Tri slope skew.

### Capture 3: Cross-Modulation (Sync, AM, Exp FM, Linear FM)
- **Goal:** Calibrate exact FM/AM modulation indices and Hard Sync phase-reset behavior.
- **Protocol:**
  - Sine Osc 2 → Sine Osc 1 at 1:1 and 2:1 pitch ratios, stepping FM amount (`0, 16, 32, 64, 96, 127`) in both **Exponential** and **Linear** FM modes (OS 1.4.1).
  - Verify Bessel sideband amplitudes to lock exact FM index curves.
  - Repeat with AM (`0..127`) and Hard Sync pitch sweeps.

### Capture 4: Curtis `PA397` LPF & 2-Pole Analog HPF
- **Goal:** Measure exact cutoff Hz curves, resonance Q, passband gain drop, self-oscillation, and OTA saturation.
- **Protocol:**
  - **LPF Cutoff Map:** Self-oscillation (4-pole, Res `127`, Oscs muted) stepped across Cutoff `0..164` → exact Hz-per-step lookup table (verify 1 semitone/step scaling).
  - **LPF Resonance & Passband Drop:** White noise + low sine through 2-pole and 4-pole LPF at Resonance `0, 32, 64, 96, 112, 127`.
  - **LPF OTA Drive Saturation:** 100 Hz & 1 kHz sine driven at increasing Osc Level + Character `Drive` into LPF to measure harmonic distortion (THD, 2nd/3rd/5th harmonic ratios).
  - **HPF Map:** White noise sweep across HPF Cutoff `0..127` at HPF Resonance `0, 64, 127` to extract cutoff Hz curve and max Q.

### Capture 5: Character Section & Layer Analog Distortion
- **Goal:** Fingerprint all 5 digital Character processors and the analog output distortion.
- **Protocol:**
  - **Girth & Air:** White noise + log sine sweep at `0, 32, 64, 96, 127` → exact EQ magnitude/phase and any nonlinear harmonic generation.
  - **Hack:** Low-frequency sine & ramp at `0..127` → exact bit-depth / quantization step formula.
  - **Decimate:** High-frequency sine & sweep at `0..127` → exact sample-rate division curve and underlying SHARC DSP sample rate.
  - **Drive (Digital) & Distortion (Layer Analog):** Calibrated amplitude-ramped 200 Hz sine at `0, 32, 64, 96, 127` → exact static waveshaper curves + pre/post tonal tilt.

### Capture 6: Envelopes, LFOs, Tuned Feedback & 4-Tap Delay
- **Goal:** Match time constants, curve shapes, and feedback pitch tracking.
- **Protocol:**
  - **Envelopes:** Record VCA Env Attack, Decay, and Release at `0, 16, 32, 48, 64, 80, 96, 112, 127` → exact min/max durations and linear/exponential segment curves.
  - **LFOs:** Record LFO-modulated pitch/amplitude at `0..127` → exact free-running Hz table.
  - **Tuned Feedback:** Measure self-oscillation pitch across Feedback Tuning `0..48` (and polarity inversion) + decay/resonance interaction with LPF.
  - **Delay Filters:** Measure Delay LPF/HPF cutoff curves in the 4-tap feedback path.

---

## 3. Automated Hardware A/B Verification Loop

Once Phase 2–4 DSP and the `.syx` importer are operational:
1. Select a curated verification suite of 20–30 diverse patches (classic analog brass/pads, complex wavetable leads, Linear FM bells, Hack/Decimate lo-fi textures, Tuned Feedback Karplus-Strong plucks, 4-tap poly-delay ambient pads, heavy Analog Distortion basses).
2. Send identical `.syx` + MIDI test clips to **Prophet 12 (Layer B)** and **`libpro24_dsp` offline CLI renderer**.
3. Run Python comparison script generating:
   - Spectral difference plots (log-frequency STFT / mel-band error)
   - Envelope amplitude alignment & phase/pitch tracking deltas
   - Automated pass/fail regression thresholds for future DSP refactors.
