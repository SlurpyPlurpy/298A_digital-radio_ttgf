<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project implements the backend of a digital amplitude modulation (AM) radio designed for the Tiny Tapeout interface. Operating from a 1 MHz system clock with an active-low reset, the sign processes signed 8-bit intermediate frequency (IF) samples (`ui_in[7:0]`) centered at a nominal carrier frequency of 455 kHz.

![FinalBlockDiagram.png](img/FinalBlockDiagram.png)

The front end of our design is a numerically controlled oscillator that generates a phase-aligned 8-bit signed local oscillator sine reference at the same 455 kHz. The mixer then multiples the signed 8-bit IF input by this sine reference to produce a 16-bit signed product. This shifts the desired modulation down to baseband but also introduces sum-frequency components at double the frequency (910 kHz). Thus, a two stage 11 tap finite impulse response filter is implemented to attenuate the high-frequency carrier and sum components along with any other unwanted noise while preserving the baseband audio band. The filter outputs a 14-bit signed result.

Following the low-pass filter, the DC removal stage suppresses residual DC offset values so the waveform is centered around zero. Then the scaling and limiting module scales and saturates the signal to a 10-bit signed range to prevent any overflow or waveform clipping. Finally the pulse width modulation (PWM) stage encodes this 10-bit result into a pulse width modulated bitstream routed to the output pin `uo_out[0]`. The duty cycle of this result represents the instantaneous amplitude of the signal, allowing audio recovery. 

## How to test

Verification is carried out in two stages: RTL simulation using cocotb and physical board testing after bring-up. In simulation, individual blocks (`nco_sine_gen`, `fir_filter`, `dc_removal`, `scaling_limiter`, and `pwm_modulator_1mhz`) are tested with directed stimuli to verify timing alignment, stopband attenuation, DC offset removal, saturation limits, and duty-cycle response. 

End-to-end top-level testing asserts `rst_n` low for several 1 MHz clock cycles, enables the module (ena asserted high), releases reset, drives signed 8-bit 455 kHz AM-modulated IF samples into `ui_in[7:0]` (modulated with test tones within the 0–5 kHz passband), and inspects or low-pass filters uo_out[0] to verify accurate baseband recovery without clipping or reset glitches. The verification involves pin-only cocotb testbench paired with the Python integer reference model.

To generate a signed 8-bit 455 kHz AM input waveform:
```
 for depth in [0.1, 0.5]:
        await reset()
        for n in range(6000):
            adc = round(80 * (1 + depth * math.cos(2*math.pi*1000*n/1e6))
                        * math.sin(2*math.pi*455000*n/1e6))
            await tick(adc)
```
Currently, one of our tests uses an input amplitude of 80 at modulation depths between 0.1 to 0.5 for example. These parameters in `test_radio.py` can be changed to test different input signals if required. 

For physical testing on the target board, a 1 MHz clock is supplied to clk and a reset sequence is applied via rst_n. Signed 8-bit digital IF samples at 455 kHz are streamed into `ui_in[7:0]` from an external digital source such as an FPGA, pattern generator, or digitizer front end. The resulting PWM output on `uo_out[0]` is measured with an oscilloscope or logic analyzer, or passed through a passive resistor-capacitor (RC) low-pass filter and optional amplifier stage to evaluate the reconstructed analog audio signal.

## External hardware

No external hardware is strictly required to simulate or verify the RTL design in a cocotb testbench. 

However, for physical board testing and signal measurement, external stimulus and observation equipment is used: a 1 MHz clock source, a digital source streaming signed 8-bit 455 kHz IF samples to `ui_in[7:0]`, and instrumentation such as an oscilloscope connected to `uo_out[0]`. A passive RC low-pass filter and speaker, earphone, or amplifier stage may also be connected to `uo_out[0]` to demodulate and monitor the analog audio output.
