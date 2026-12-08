## Numerically Controlled Oscillator (NCO)

### SUMMARY
This project uses a quarter-wave lookup NCO to synthesize a 455 kHZ local sine reference at 1 Megasample per second. Its output provides the reference carrier required by the mixer to down-convert the incoming 455 kHz intermediate frequency (IF) signal to baseband.

### DESIGN
* **Phase Accumulator:** A 24-bit unsigned register (`phase`) increments on every rising edge of the 1 MHz clock (`clk`) by a fixed tuning word `7633633` (`0x747A81`) whenever `rst_n` is high, wrapping modulo $2^{24}$:

$$
f_{\text{out}} = \frac{7633633}{2^{24}} \times 1\,000\,000\text{ Hz} \approx 455\,000.01\text{ Hz}
$$

* **64-Entry Sine ROM:** The top 6 bits of the accumulator (`lut_addr = phase_acc[23:18]`) index a 64-entry combinational lookup table (`sine_wave_rom`) ranging from -124 to +124, and drives `sine_reference`
* **Phase step per LUT index:**
  * 6 bits (64 entries): $\Delta\theta_6 = \frac{360^\circ}{64} = 5.625^\circ \approx 0.098175\text{ rad}$
  * 8 bits (256 entries): $\Delta\theta_8 = \frac{360^\circ}{256} = 1.40625^\circ \approx 0.024544\text{ rad}$ (4x finer phase angle), also $\Delta y$ would jump by 4 times less
    * However, 64 entires * 8 bits = 512 bits of table entries vs. 256 entries * 8 bits = 2048 bits which requires 4 times more space
* **Note:** 8 bits for each sine entry to keep the multiplier (8x8) compact

### TEST
`test_nco_455khz.py` verifies phase progression, quarter-wave mirroring, and output frequency accuracy against the Python reference table (`SINE`).

The following cases are tested:
1. Reset behavior: Assert `rst_n = 0` and verify `phase == 0` and `sine_reference == 0`.
2. Cycle-by-cycle stepping: Clock the NCO at 1 MHz and check that `phase_acc` advances by `7633633 mod 2^24` per cycle and `sine_reference` matches the 64-entry table.
3. Waveform & spectral check: Capture output samples (`nco_waveform.png`) to confirm periodicity near 455 kHz.

---

## Digital Mixer

### SUMMARY
The synchronous signed multiplier is used to demodulate the incoming 455 kHz AM IF signal down to baseband by multiplying it with the NCO's 455 kHz sine reference. Its output contains the baseband audio envelope (plus a carrier-derived DC offset) alongside a double-frequency image at 910 kHz

### DESIGN
* **Product Demodulation:** On each rising clock edge (1 MHz), the mixer multiplies the 8-bit signed IF sample (`if_sample`, `ui_in[7:0]`) by the 8-bit signed NCO output (`sine_reference`, -124 to +124):

$$
\cos(\omega_c t) \cdot A[1 + m(t)]\cos(\omega_c t) = \frac{A}{2}[1 + m(t)] + \frac{A}{2}[1 + m(t)]\cos(2\omega_c t)
$$

* **Output Registration:** Although two 8-bit signed numbers have a worst-case product of (-128) × (-128) = +16384 (16-bit signed), bounding `sine_reference` to [-124, +124] restricts the product to [-15872, +15748], which fits cleanly inside 15 signed bits inside the 16-bit signed output register (`mixer_sample`).
* **Reset State:** Asserting `rst_n = 0` synchronously/asynchronously clears `mixer_sample` to `16'sd0`.

**Parameters:**

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| IF Input (`if_sample`) | 8-bit signed ([-128, +127]) | Centered at 455 kHz |
| NCO Input (`sine_reference`) | 8-bit signed ([-124, +124]) | Coherent 455 kHz carrier reference |
| Output (`mixer_sample`) | 16-bit signed ([-15872, +15748]) | Active range fits in 15 signed bits |
| Baseband Component | 0–5 kHz + DC | Envelope recovery term |
| High-Frequency Image | 85–95 kHz (folded from 910 kHz) | Rejected by downstream two-stage FIR filter |

### TEST
`test_mixer_455khz.py` verifies signed multiplication accuracy and AM down-conversion behavior.

The following cases are tested:
1. Reset & zero-input check: Verify `mixer_sample == 0` under reset and when `if_sample == 0`.
2. Signed boundary products: Drive `if_sample` with +127, 128, +1, and 1 against the running NCO reference and verify exact 16-bit signed products (`if_sample * sine_reference`).
3. AM envelope down-conversion: Drive a 455 kHz AM waveform (`AMPLITUDE = 70`, `MODULATION_INDEX = 0.7`, `AUDIO_FREQ = 1 kHz`) and inspect the output spectrum (`mixer_455khz.png`) to confirm baseband audio energy at 1 kHz and image energy around 90 kHz.

---

## DC Removal

### SUMMARY
This project uses a first-order recursive exponential moving-average (EMA) high-pass filter to remove the carrier-derived DC offset from the FIR filter output while keeping the 0–5 kHz message band. Its output centers the audio waveform around zero before scaling and limiting.

### DESIGN
* **Fixed-Point Scaling:** The 14-bit signed input (`sample_in`) is left-shifted by 11 bits (`scaled_sample = {sample_in, 11'b0}`, equivalent to multiplying by 2048) to align with the 25-bit signed accumulator `avg_reg`.
* **Enabled Recursive Update:** On each rising clock edge when `rst_n` is high and `sample_en` is asserted, the filter computes `error = scaled_sample - avg_reg` and updates `avg_reg` by shifting `error` arithmetically right by 9 bits ($\alpha = 2^{-9} = 1/512$):

$$
\text{avg\_reg}[n+1] = \text{avg\_reg}[n] + (\text{error}[n] \ggg 9)
$$

* **High-Pass Output:** Subtracting `avg_reg` from scaled_sample (`dc_removed = scaled_sample - avg_reg`) and taking `dc_removed[24:11]` produces the 14-bit signed AC audio output (`audio_out`), discarding the 11 fractional bits (`dc_removed[10:0]`).
* **Cutoff Frequency:** With $\alpha = 1/512$ at $f_s = 1\text{ MS/s}$, the single-pole high-pass -3 dB corner is approximately:

$$
f_c \approx \frac{\alpha \cdot f_s}{2\pi} = \frac{1\,000\,000}{2\pi \times 512} \approx 311\text{ Hz}
$$

  * frequencies below this cutoff are attenuated
  * smaller shift would result in a higher cutoff frequency → may remove low audio tones along with the DC
    * e.g. for a shift of 8 bits, divisor is 256, frequency would then be around 622 Hz, time constant is 256 samples (256 us) which is 2 times faster but cutoff is higher
      * time constant $\tau$: it takes 256 samples for the average to get to around 63.2% of the DC jump
      * approximately settled at $5\tau$: 1280 cycles, 1.28 ms
  * larger shift changes `avg_reg` more slowly so it takes thousands of samples to settle after reset or a sudden DC jump
    * e.g. for a shift of 10 bits, the divisor is 1024, resulting in a cutoff frequency of 155.4 Hz, time constant of 1024 samples (1.024 ms), settles in 5.12 ms
  * at a shift of 9 bits: time constnat of 512 cycles (512 us) and settles in 2.56 ms
* from [1]:<img width="922" height="344" alt="image" src="https://github.com/user-attachments/assets/7d0da151-d34e-4230-b476-839f48c7a0ab" />

  * so at an error shif tof 8 bits, we would filter out all of the lower range including some mid

#### Proof for Cutoff Frequency:

$$
\text{avg}[n] = \text{avg}[n-1] + \frac{1}{2^k}\Bigl(x[n] - \text{avg}[n-1]\Bigr)
$$

$$
y[n] = x[n] - \text{avg}[n]
$$

First take the z-transform ($z = e^{j\omega}$ with normalized angular frequency $\omega = 2\pi f / f_s$):

$$
\frac{\text{Avg}(z)}{X(z)} = \frac{2^{-k}}{1 - (1 - 2^{-k})z^{-1}}
$$

Subtracting that low-pass average from $X(z)$ gives the high-pass transfer function:

$$
H(z) = \frac{Y(z)}{X(z)} = 1 - \frac{2^{-k}}{1 - (1 - 2^{-k})z^{-1}} = \frac{(1 - 2^{-k})(1 - z^{-1})}{1 - (1 - 2^{-k})z^{-1}}
$$

The magnitude squared at frequency $f$ is:

$$
|H(e^{j 2\pi f / f_s})|^2 = \frac{(1 - \alpha)^2 \cdot 2\bigl(1 - \cos(2\pi f / f_s)\bigr)}{1 + (1 - \alpha)^2 - 2(1 - \alpha)\cos(2\pi f / f_s)}, \qquad \alpha = 2^{-k}
$$

For $\omega \ll 1$, $\cos\omega \approx 1 - \omega^2/2$, $\sin\omega \approx \omega$, -3 dB gain occurs at $20 \log_{10}(|H|) = -3$. Thus, at $|H| = 1/\sqrt{2}$:

$$
2\pi f_{-3\text{dB}} \approx \alpha f_s \implies f_{-3\text{dB}} \approx \frac{f_s}{2\pi \cdot 2^k}
$$

* **Note:** Keeping `avg_reg` in 25-bit signed fixed point (11 fractional bits) replaces a multiplier with an arithmetic right shift (`>>> 9`) and reduces steady-state truncation error while tracking slow DC shifts.

### TEST
`test_dc_removal_comprehensive.py` verifies reset behavior, `sample_en` gating, DC convergence, and AC passband output against the Python reference model.

The following cases are tested:
1. Reset & zero input: Verify `avg_reg == 0` and `audio_out == 0` under reset and zero input.
2. `sample_en` gating & DC step response: Confirm `avg_reg` holds steady when `sample_en == 0` and converges when `sample_en == 1` under a constant DC offset.
3. Modulated signal & random/boundary inputs: Check AC waveform recovery with DC removed and test extreme/randomized sample sequences.

---

## Scaling and Limiter

### SUMMARY
This project uses an arithmetic right-shift and saturating limiter to map the 14-bit signed AC audio signal into the 10-bit signed range (-512 to +511) expected by the PWM modulator. Its output prevents numeric wrap-around distortion when signal peaks exceed the 10-bit range.

### DESIGN
* **Gain Scaling (÷ 4):** The 14-bit signed input (`audio_in`) is shifted arithmetically right by 2 bits (`scaled_audio = audio_in >>> 2`), matching signed division by 4.
* **Combinational Clamping:** An `always @(*)` block clamps `scaled_audio` to the 10-bit signed range:
  * If `scaled_audio > 14'sd511`, `audio_out = 10'sd511`.
  * Else if `scaled_audio < -14'sd512`, `audio_out = -10'sd512`.
  * Else `audio_out = scaled_audio[9:0]`.
* **Note:** Shifting right by 2 bits (`>>> 2`) reduces magnitude by 4x in hardware with zero multiplier logic, and explicit saturation clamping avoids two's-complement wrap-around on large peaks.

### TEST
`test_scaling_limiter_comprehensive.py` verifies division behavior and saturation boundaries against the Python reference.

The following cases are tested:
1. Zero & small-signal scaling: Verify `audio_out` for 0, small positive values, and negative values (`>>> 2`).
2. Saturation boundaries: Test values around +2044..+2048 (+511 clip) and 2048..-2052 (512 clip), plus full-scale 14-bit extremes.

---

## PWM Modulator

### SUMMARY
This project uses a 5-bit (32-cycle) double-buffered Pulse-Width Modulator (PWM) to convert the 10-bit signed audio signal (-512 to +511) into a 1-bit digital output (`pwm_out`) at a 1 MHz clock. Its output produces a 31.25 kHz PWM carrier that can be filtered externally to recover audio.

### DESIGN
* **32-Cycle Frame Counter:** A 5-bit counter (`pwm_counter`) resets to 0 on `!rst_n` and increments 0..31 on every 1 MHz clock edge, giving a 32 µs frame period (1 MHz / 32 = 31.25 kHz PWM frequency).
* **Duty-Cycle Mapping:** `mapped_duty = audio_in[9:5] + 5'sd16` maps the top 5 bits of the 10-bit signed input (`audio_in[9:5]`, representing -16 to +15 in steps of 32 audio counts) into a 5-bit unsigned duty value (0 to 31), with 0 input mapping to 16 / 32 (50% duty).
* **Double-Buffered Output:** `pending_duty` captures `mapped_duty` on each clock edge (resets to `5'd16`), `active_duty` loads `pending_duty` when `pwm_counter == 5'd31` (resets to `5'd16`), and `pwm_out` drives 1 when `pwm_counter < active_duty` and 0 otherwise (resets to `1'b0`). The lower 5 bits `audio_in[4:0]` are unused.
* **Choice of 5 bits:** using the upper 5 bits (`audio_in[9:5]`) for a 32-step PWM frame avoids a high-frequency counter (> 32 MHz) while keeping the PWM carrier at 31.25 kHz, well above the 0–5 kHz message band.

### TEST
`test_pwm_modulator_comprehensive.py` (alongside `test_radio_pins`) verifies frame rollover, duty-cycle counts, and output behavior.

The following cases are tested:
1. Reset & 50% duty: Verify reset state and check 64 high cycles out of 128 clocks (4 frames) when `audio_in == 0`.
2. Min/max duty & frame updates: Test boundary inputs (512 and +511) and check `active_duty` updates at `pwm_counter == 31`.
3. Modulated audio input: Drive time-varying audio samples into `audio_in` and check resulting pulse widths.

---

## REFERENCES
[1] E. Finn, “Audio Frequency Chart: EQ Bands & Instruments,” SoundForgePro, https://soundforgepro.com/audio-frequency-chart/ (accessed Dec. 8, 2026).
