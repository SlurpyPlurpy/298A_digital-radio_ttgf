# End-to-end MATLAB tests

## Receiver Characteristics Test

**Summary:** The purpose of this test is to verify how the complete receiver (simulated in MATLAB) affects audio tones at different frequencies. It sends 75%-modulated AM into the modeled receiver, sweeps message tones from 25 Hz to 5 kHz, and measures the reconstructed audio.

The script simulates the ADC input, local oscillator and mixer, FIR filter, DC removal, limiter, PWM output, and an assumed 5.5 kHz low-pass reconstruction filter. It is intended to show the receiver’s overall audio response, including changes in audio level, phase, timing, and distortion. 

**Graph Output:**

![ReceiverCharacteristicsGraph.png](img/ReceiverCharacteristicsGraph.png)

1. **Magnitude Response:** shows recovered tone level relative to the original tone. 
    - The vertical axis is in dB, where 0 dB means the tones have the same amplitude and a negative value means the recovered tone is smaller
    - The dashed line is a theoretical reference based on the modeled FIR, DC tracker, PWM-frame averaging, and reconstruction filter
    - The solid line is the complete fixed-point simulation
2. **Phase Response:** shows the phase shift in the recovered tone’s peaks relative to the input at the chosen time reference. 
    - Positive values indicate a lead; negative values indicate a lag.
3. **Group Delay**: shows an estimate of how the receiver’s timing changes with frequency. 
4. **Total Harmonic Distortion (THD):** compares unwanted tones at multiples of the input frequency with the wanted tone. The calculation includes harmonics below the assumed 5.5 kHz filter cutoff.
    - Note: `NaN` means there were no harmonics in that band to measure. It does not mean zero distortion at that frequency.
    - THD is calculated after subtracting the DC average, so it does not include the offset.

**Script Output (Not all points shown for the sake of space):**

```
Receiver audio response at 75% AM:
    Tone_Hz    RecoveredGain_dB    Phase_deg    PhaseEquivalentTimeShift_ms    GroupDelay_ms    InBandTHD_pct    LimiterClip_pct    RecoveredDC
    _______    ________________    _________    ___________________________    _____________    _____________    _______________    ___________

       25           -19.621          85.545                 -9.505                0.63496          45.709               0             -0.08261 
       50           -18.378          79.831                 -4.435                0.53902          45.826               0            -0.081889 
      100            -10.94          70.992                 -1.972                0.45744          17.816               0            -0.082476 
      200           -5.1143          55.129               -0.76568                0.39354          9.5762               0            -0.083088 
      300           -3.0607          42.657               -0.39497                0.26534           5.858               0            -0.084566 
      500           -1.3784          26.472               -0.14707                0.14513          3.3448               0            -0.080879 
     1000          -0.44361          6.0843              -0.016901               0.073371          1.7516               0            -0.081035 
     2000          -0.28305         -13.149               0.018262               0.045835          0.5767               0            -0.080552 
     3000          -0.26766         -26.917               0.024923               0.035929             NaN               0            -0.084109 
     5000           -0.3245         -51.952               0.028862                0.03477             NaN               0            -0.068952
```

- **`RecoveredGain_dB`:** recovered tone level relative to the input.
- **`Phase_deg`:** phase shift relative to the input.
- **`PhaseEquivalentTimeShift_ms`:** equivalent time shift of the phase shift at that tone frequency.
    - A negative value indicates a phase lead, not negative physical delay.
- **`GroupDelay_ms`:** estimated change in timing across frequencies.
- **`InBandTHD_pct`:** harmonic distortion as a percentage, representing how strong the harmonics are relative to the main tone.
    - e.g. 5% means the harmonics together have an RMS level equal to 5% of the main tone’s RMS level
- **`LimiterClip_pct`:** percentage of samples that reached the limiter bounds.
- **`RecoveredDC`:** average output offset, in the test’s normalized audio units. THD subtracts the average before calculating harmonic levels, so THD does not include this offset.

**Interpretation of results:**

- The recovered level is essentially flat above about 900 Hz
    - it is about 0.4–0.5 dB below the input near 1 kHz
    - it is about 0.2–0.3 dB below from roughly 2–5 kHz.
    - This corresponds to approximately 94–98% of the input tone amplitude:
- The receiver reduces bass more strongly:
    - The recovered level is about 28% of the input at 100 Hz, 56% at 200 Hz, and 70% at 300 Hz. It is only about 10–12% at 25–50 Hz.
    - The response is approximately 3 dB below its high-frequency level near 300 Hz, indicating a low-frequency cutoff in that region. This is consistent with the DC-removal stage, which removes steady offsets but also weakens slowly varying audio.
- The very-low-frequency measurements show a possible quantization floor:
    - from 25–40 Hz, gain stays near −19.6 dB even as frequency changes.
    - THD is also high there, around 39–46%.
    - Both results suggest that rounding and the PWM’s discrete duty levels have a large effect when the recovered tone is small. The recovered DC offset, around −0.08 normalized units, is also large compared with the recovered 25–50 Hz tone.
- Phase shift changes significantly with frequency:
    - The DC removal stage causes low frequencies to lead the original signal. This is to be expected, as the DC removal step is essentially a high-pass filter; this produces a phase lead close to 90 degrees near 0, with that lead shrinking as frequency increases.
    - The FIR and PWM timing causes higher-frequencies to lag the original signal. The FIR and PWM add a fixed timing delay, which causes larger phase lag at higher frequencies.
- Group delay is much larger at lower frequencies, which is likely due to the DC removal stage's strong influence around the bass cutoff.
- THD generally decreases at higher frequencies:
    - it is about 5.9% at 300 Hz and is mostly below 1.5% above roughly 750 Hz.
- The limiter reports no clipping for this test, meaning the audio stayed within the limiter’s range at 75% modulation depth and a 70-count carrier level.

Overall, the simulated receiver passes mid-to-high-frequency tones with little loss, but significantly reduces bass below around 300 Hz. Important to note that changing the input level may change the measured gain and distortion because of rounding, PWM resolution, and possible clipping. Thus, we may observe worse results with quieter tones.

---

## Audio Test

**Summary: t**he purpose of this test verify how the complete receiver (simulated in MATLAB) recovers a short WAV recording after mixing, filtering, DC removal, scaling, limiting, and PWM encoding. 

The WAV recording is converted to mono before being inputted through the simulated radio. The script also saves that mono signal as a reference, alongside the recovered audio, so that a fair comparison can be made between the two.

**Note:** This is a behavioral simulation of the project. The test assumes that the transmitted carrier is aligned with the receiver’s local oscillator, and that audio reconstruction from PWM is done with an external low-pass filter with a 5.5 kHz cutoff.

The original recording is titled `BuddyHollySample_mono_reference.wav` and the recovered audio is titled `BuddyHollySample_mono_recovered.wav`.

**Graph Output:**

![AudioTestGraph.png](img/AudioTestGraph.png)

1. **Whole Mono Recording:** overlays the mono reference and recovered audio for the full clip
2. **Audio Excerpt:** shows a zoomed-in sample near the loudest input to make waveform differences more easily visible
3. **Error:** Shows recovered audio minus the original reference across the recording. 

**Script Output:**

```matlab
WAV RMS error: 69.55% full recording, 60.82% in 20 Hz to 5 kHz.
An  (NaN) percentage means the reference has zero energy.
Saved /MATLAB Drive/BuddyHollySample_recovered.wav (file amplitude divisor 1.1707).
Saved mono reference: /MATLAB Drive/BuddyHollySample_mono_reference.wav
Saved recovered audio: /MATLAB Drive/BuddyHollySample_recovered.wav
Shared playback amplitude divisor: 1.1707
```

**Results and Interpretation**

At 75% modulation, RMS error was 69.55% across the full recording and 60.82% within 20 Hz–5 kHz. 

- 20 Hz to 5 kHz was the initial target audio band for our digital receiver
- The lower RMS error in-band suggests that some error comes from frequencies outside the intended audio band, but significant differences remain within the band
- The waveform plots show that the recovered signal follows broad changes in the recording but differs in local amplitude and timing.
- In listening to the two samples, the recovered clip is noticeably lower quality than the original, but the song is still very much discernable. Notably, the recovered audio sounds similar to the original with a high-pass filter applied. This aligns with the results of the [receiver characteristics test](#receiver-characteristics-test), which found that the receiver tends to attenuate lower frequencies more.