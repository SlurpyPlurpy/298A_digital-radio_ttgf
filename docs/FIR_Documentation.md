# FIR Documentation

**Summary:** This project uses an FIR filter to remove the high-frequency image produced by the multiplier and preserve the 0-5kHz message signal. Its output contains the recovered envelope, including the carrier-derived DC component that is removed in a later stage. 

This document describes the filter’s parameters, how the filter was implemented, and the tests associated with the filter.

---

## Implementation

#### Design

![FIR_BlockDiagram.png](img/FIR_BlockDiagram.png)

The multiplier input is 16 bits wide and the NCO reference ranges from -124 to +124, so the resulting product fits in 15 signed bits. For each valid sample, it subtracts the oldest value from the running sum and adds the newest. Both stages operate at a sample rate of 1 MS/s.

#### **Filtering:**

Mixing a 455kHz IF carrier produces an image centered at 910 kHz, which is folds to 90 kHz at our sample rate of 1 MS/s. A message bandwidth of 5 kHz spreads that image across 85-95kHz.

In order to filter out the high-frequency image effectively, the filter uses a two-stage, 11-sample moving sum on incoming samples. An 11-sample moving sum has a frequency-response null at:

$$
f_{\mathrm{null}}=\frac{f_s}{11}=\frac{1\,000\,000\ \mathrm{Hz}}{11}\approx 90.91\ \mathrm{kHz}
$$

which falls close to the image center. Through preliminary MATLAB tests, it was determined that the two-stage sum produced a worst-case rejection of 46.23 dB over the image band. See [FIR Candidate Tests](https://app.notion.com/p/FIR-Documentation-Draft-4230281abc4580dab7d4c314dbd2665e?pvs=21) below for more information on those tests.

#### Fixed-point Precision and Storage Reductions

The final design discards 5 low bits before stage 1 and 4 low bits before stage 2. This saves a total of 168 bits across both stages, between the history bits and accumulators. The trade-off is a loss of audio quality and a reduction in gain:

- See [MATLAB Testing](https://app.notion.com/p/FIR-Documentation-Draft-4230281abc4580dab7d4c314dbd2665e?pvs=21) for an analysis of the recovered waveform fidelity.
- Ignoring quantization, the shifts reduce the raw amplitude gain by a factor of $2^{5+4}=512$ relative to the unshifted cascade. Each moving sum has a DC gain of 11, giving a nominal overall DC gain of $121/512 \approx 0.2363$.

---

## Parameters

#### Signal Parameters

| Parameter | Value | Notes |
| --- | --- | --- |
| IF Carrier | 455 kHz | Assumed to be aligned in phase with the reference carrier |
| Desired message band | 0-5 kHz |  |
| Mixer image (to reject) | 85–95 kHz | Centered at 90 kHz after the 910 kHz mixer term folds at 1 MS/s |
| Sample Rate | 1 MS/s |  |
| Clock Speed | 1 MHz |  |

#### Filter Parameters

| Parameter | Value |
| --- | --- |
| Effective FIR Length  | 21 Taps |
| Stage 1 widths | 10-bits input, 14-bit sum |
| Stage 2 widths | 10-bit input, 13-bit sum |
| Output Format | 14-bit signed |

---

## **RTL Tests (CocoTB)**

`test_fir.py` verifies that the FIR filter’s outputs for a given set of inputs match what is expected, based on a reference written in Python.

The following inputs are tested:

1. Reset and input 30 zeroes; verify that the FIR outputs only zeroes
2. Input one sample of 127, followed by a stream of zeroes
3. Hold the input at 127, -128, and -1 for 40 samples each; verify that the output changes even if the input stays constant (due to the NCO)
4. Generate a stream of 1000 random inputs (with a set seed so the inputs are repeatable) with a reset in the middle; verify that the output matches what’s expected
5. One final reset and 30 zeroes

---

## **MATLAB Testing**

#### FIR Candidate Test

**Summary:** This test compared the frequency responses of four candidate FIR filters in MATLAB, with the goal of identifying a suitable design for the project. The filter had to meet two targets: gain variation within **0.5 dB** across the 0-5 kHz message band and at least 40 dB of attenuation throughout the 85-95 kHz image band. The two-stage moving average was the only filter that met both targets.

The following filters were tested:

1. 9-tap FIR w/ 40dB target cutoff
2. 13-tap FIR w/ 40dB target cutoff
3. 11-sample moving average
4. Two 11-sample moving averages, in series

Short filters were chosen because chip area is limited, and a longer FIR would need more storage for past samples.

These filters yielded the following results:

![FIR_CandidateTest.png](img/FIR_CandidateTest.png)

| FIR Candidate | Passband Variation (dB) | Worst-case Image Attenuation (dB) |
| --- | --- | --- |
| 9-tap | 0.01  | 3.40  |
| 13-tap | 0.02  | 7.15  |
| 11-sample moving average | 0.04  | 23.11  |
| Two 11-sample moving averages | 0.09  | 46.23  |
- **Passband Variation:** difference between the highest and lowest gain in the message band.
- **Worst-case Image Attenuation:** smallest attenuation anywhere within the image band.

The 9-tap and 13-tap filters kept the message band nearly flat. However, their gain fell too slowly above the passband, so they provided only 3.40 dB and 7.15 dB of worst-case image attenuation; both fell short of the 40 dB target.

The 11-sample moving average had a strong dip at approximately 90.91 kHz, close to the 90 kHz image center. This single stage implementation strongly suppressed frequencies near the dip, but its worst-case attenuation across the full image band was only 23.11 dB. 

Adding a second identical stage applied the same attenuation again at each frequency, increasing the worst-case value to 46.23 dB. We selected the two-stage design because it exceeded the image-attenuation target by 6.23 dB while keeping passband variation to 0.09 dB.

#### Recovered Waveform Fidelity of the Final FIR Implementation

**Summary:** The following tests aimed to verify how accurately the FIR filter could recover a 1kHz sinusoidal message from a 455kHz AM carrier. The simulated receiver used the [5 4] rounding scheme, where 5 bits are dropped before stage 1 and 4 bits are dropped before stage 2. It’s output, after DC removal, was compared with the original clean message. Waveform error was measured over the 20 Hz–5 kHz audio band.

**Figure 1: Recovered AM Audio at 75%**

![FIR_FidelityTest_Fig1.png](img/FIR_FidelityTest_Fig1.png)

Figure 1 shows the results with an input at **75% modulation**. Audio amplitude is expressed in output **counts**, where one count corresponds to one numerical step in the receiver’s digital audio output.

1. **Audio Spectrum (Top Graph):** Shows the frequency spectrum of the recovered audio vs. the original message. 
    - The original message (in blue) is a clean sine wave, so the graphs shows a single spike at 1kHz as expected.
    - The recovered audio (in orange) contains small harmonics visible at 2, 3, 4, and 5kHz. Together, these harmonics produced only 0.060% total harmonic distortion relative to the desired recovered frequency.
2. **Waveform (Middle Graph):** Overlays the original and recovered waveforms on top of each other. The two waveform traces nearly overlap over the three cycles shown.
3. **Error (Bottom Graph):** Shows the instantaneous difference between the recovered and original waveforms. Over the 100ms measurement, the difference was 0.135% of the ideal waveform RMS.

**Figure 2: Recovered Waveform Error Across Modulation Depths**

![FIR_FidelityTest_Fig2.png](img/FIR_FidelityTest_Fig2.png)

Figure 2 shows how the RMS error of the output signal varies as the input AM modulation depth changes. 

- For input signals at 50%, 75%, and 100% modulation, the resulting relative errors were all less than 1%. The lowest tested depth with less than 1% error was 10%.
- The effects of rounding are most noticeable at lower modulation depths, with an input signal at 0.1% modulation depth resulting in 65.644% relative error compared to the original message.

Notably, most AM radio stations operate at modulation depths of ≥75%. At these modulation depths, the final FIR receiver closely reproduces the the 1kHz message.