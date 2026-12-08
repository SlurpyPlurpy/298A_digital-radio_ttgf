### Summary
The purpose of this test is to verify that the complete digital radio hardware matches a cycle-accurate Python reference model (`RadioModel`) using only external top-level pins (`ui_in`, `uio_in`, `clk`, `rst_n`, `ena`, `uo_out`, `uio_out`, `uio_oe`) at a 1 MHz clock (1,000 ns period). Because it avoids internal hierarchy paths (`dut.user_project`), the same test can run against both RTL and a synthesized gate-level netlist for functional equivalence at 1 MHz, while static timing analysis checks physical gate delays.

1. **Silent**
   * Zero input for 128 cycles → should result in 64 high cycles and 64 low cycles for a duty cycle of 50%.
<img width="2709" height="528" alt="image" src="https://github.com/user-attachments/assets/03a52328-8d6f-47a1-81f3-cfbaa7fb7512" />

2. **Reset**
   * Ensure that when `rst_n` goes low (`0`), `uo_out` should drop to `0` right away.
<img width="2670" height="514" alt="image" src="https://github.com/user-attachments/assets/d6666201-0739-4f33-8cb7-029d2876a182" />

3. **DC Extremes**
   * Test 64 cycles of DC values (e.g. `+127`, `-128`, `-1`) → should be filtered out by the low pass FIR filter thus we should see a continued 50% duty cycle here.
<img width="1522" height="467" alt="image" src="https://github.com/user-attachments/assets/b0410663-241e-4010-a4d5-8b244c629a14" />

4. **Impulse Response**
   * Similarly, a single-cycle impulse should settle back to a 50% duty cycle (it should have at most a 1-tick transient nudge before settling back to 50%).
<img width="2704" height="628" alt="image" src="https://github.com/user-attachments/assets/a82da495-20e1-474d-8c3f-f8cae84a5992" />

5. **End to End AM Demodulation**
   * Tests a 455 kHz carrier at 10%, 50%, etc. modulation depths to ensure the PWM output matches the `RadioModel` output on every clock edge.
   * **Radio Model:** works through the math of the pipeline in Python as a secondary check:
     * **NCO and Mixer:** generates the 455 kHz carrier and multiplies with the incoming signed sample.
     * **Filter:** shifts the mixed sample through an 11-tap moving average stage twice to filter out high-frequency products.
     * **Average and Limiter:** tracks average DC offset so they don't distort the audio then clamps audio into the bounded range.
     * **PWM:** computes the duty cycle and updates once every 32 cycles and outputs a `1` or `0` PWM bit.
