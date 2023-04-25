Project by _Simon Nakane Marcil_.

The Wavetable project experiments implementation of modern wavetable synth techniques. The Daisy Patch Submodule is used as a target hardware for the implementation. This is a final Project for the course MUMT 307 Music and Audio Computing 2 at McGill University.

# Objective
In class, we learned how wavetables are useful to synthesise a basic sinewave. However, looking into wavetable synthesis for a more general application with arbitrary waveforms, there are additional things to consider in its implementation. The objective of this project is to further explore wavetable synthesis implementation for arbitrary waveforms.

Furthermore, there's incentive to generalize the understanding of how to implement a quality wavetable. As such, this wavetable can be implemented for any project or even on a target hardware such as the [Daisy Patch Submodule](https://www.electro-smith.com/daisy/patch-sm) from Electrosmith.

# Research/Background
Wavetable Synthesis repeatedly reads over a circular buffer containing a single period of a wave to produce a tone. This buffer is called the wavetable and contains audio samples. In order to produce sound at different the musical tones, the phase increment is varied. This increment represent the speed at which our reading pointer advances through the wavetable. This way a single period can last longer or shorter to play a desired frequency.

## Interpolation
Iterating through the buffer is not always an integer value. Introducing variable phase increment, the synthesizer will be expected to read a value between two samples in our table. Since the value is non-existent in the table, we will interpolate a value with surrounding samples. Interpolation techniques can vary depending on the number of samples used.

The most basic interpolation technique is linear interpolation which uses the two closest samples. Simply said linear interpolation is the value of the pointer when drawing a line between two points. With the same idea, a higher order polynomial function can traced with more points. Cubic interpolation uses four adjacent points.
An ideal interpolation technique uses the sinc function. However, the drawback of using an ideal interpolation is its computational requirement. An ideal situations uses infinitely as many samples to accurately interpolation a value.
>![Lagrange interpolation function](https://github.com/SimonNM/MUMT307-Wavetable/blob/main/wiki%20images/lagrange-interpolation-function.jpg)

Generally speaking, cubic interpolation is already effective for its computational requirement. A small detail that can make a difference is when transitioning between sets of points. The next set of four points can result in a change in the slope of the curve. It might not be significant difference, but smoothing out the slope transitions can help with it sounding more natural. Thus, there's a less restrained interpolation functions called Hermite interpolation.
> [Interpolation demo](https://www.desmos.com/calculator/yg7r1ty50e) (Desmos)

## Anti-aliasing
The biggest concern using wavetables with arbitrary waveforms is aliasing. An arbitrary waveform can have multiple harmonics. When changing playback frequency, it shifts these harmonics in the frequency domain. As such, our output is subject to alias if these harmonics are shifted above Nyquist frequency. The Nyquist frequency is based on the audio sampling rate. Aliasing is a type of distortion that can occur when a sampled signal incorrectly represents high-frequency components with lower frequencies.

A classical technique to prevent aliasing with wavetable is oversampling. Oversampling digitally increases the signal's sampling rate. With a higher sampling rate, high frequencies can effectively be represented as the Nyquist frequency increased. Being able to represent higher frequencies digitally, a lowpass filter (LPF) can be applied to remove harmonics subject to alias which were above the original Nyquist frequency. After this post processing step, the filtered signal can be down sampled to playback at the original sampling rate.

A more modern technique bandlimits the wavetable with Fourier transform. Rather than anti-aliasing in the time domain, this techniques modifies the signal directly in the frequency domain. With a fixed table size (number of samples in wavetable), the waveform can be represented with a fixed number of harmonics. Thus, the fast Fourier transform (FFT) is used to convert the signal into its harmonic representation. Given the fundamental frequency at which the tone will play, the shift in the frequency domain can be derived as each harmonics will be multiples of the fundamental. Knowing the harmonics and at what frequency they are, harmonics above the Nyquist frequency can be zeroed. This Keeps only the harmonics that will not alias. A bandlimited signal can be reconstructed with the inverse FFT.

Implementation theory mainly based on [Practical Guide to Optimized High-Quality Wavetable Oscillators - Matt Tytel - ADC21](https://youtu.be/qlinVx60778).

# Results
My experimentation started by implementing the techniques mentioned above into MATLAB. In the `matlab script` folder, `WavetableDemo.mlx` demonstrates the effect of combining different techniques with bandlimiting with FFT. Similarly, `WavetableOversampleDemo.mlx` shows different combination with the oversampling technique. For modular use `linInterp.m`, `cubInterp.m`, and `hermInterp.m`, implements the different interpolation technique as a MATLAB function. `fftbandlimit.m` is also the bandlimiting function for the same reason.

Not only can the effect of anti-aliasing be heard with a sawtooth wave but it can be seen with the following graphical figures.

## Results of bandlimiting with FFT:
![Bandlimited signal](https://github.com/SimonNM/MUMT307-Wavetable/blob/main/wiki%20images/fft_bandlimited-signal.png)

Here we can see the original sawtooth wave in blue and the bandlimited signal in orange. Notice how the in the frequency domain, all harmonics above 24 kHz (Nyquist frequency) is zeroed out.

![Wavetable output with original signal](https://github.com/SimonNM/MUMT307-Wavetable/blob/main/wiki%20images/original-freq_dom.png)
![Wavetable output with bandlimited signal](https://github.com/SimonNM/MUMT307-Wavetable/blob/main/wiki%20images/bandlimited-freq_dom.png)

These figures shows the frequency analysis of a 1 second output from a wavetable synthesizer. The figure on top is the frequency analysis of output synthesized with the original sawtooth waveform. The bottom uses the bandlimited sawtooth to synthesize the sound. Compare the two and the latter figure clearly has less distortion or unwanted harmonics.

## Result of oversampling signal:
![LPF frequency response](https://github.com/SimonNM/MUMT307-Wavetable/blob/main/wiki%20images/LPF_response.png)
After oversampling the signal, it is filtered through a finite impulse response (FIR) LPF. The figure above shows the frequency response of the LPF. It's coefficients are derived from the sinc function.

![Oversample output with original signal](https://github.com/SimonNM/MUMT307-Wavetable/blob/main/wiki%20images/oversmpl_original-freq_dom.png)
![Oversample output with filtered signal](https://github.com/SimonNM/MUMT307-Wavetable/blob/main/wiki%20images/oversampled-freq_dom.png)

Same as before, these figures shows the frequency analysis of a 1 second output from a wavetable synthesizer. The figure on top is the frequency analysis of output synthesized with the original sawtooth waveform. The bottom filters the oversampled sawtooth. Compare the two and there's less impact than the previous bandlimited results. The latter figure slightly cleans up the higher harmonics that was aliased.

# Implementation
To implemented a wavetable as above on hardware certain components are required. To test or as an example scenario to use a wavetable synthesizer, a monophonic MIDI interface was implemented on the Daisy Patch Submodule. The MIDI interface took the advantage of the MIDI handler defined in the Daisy library. Simple as detecting the most recent "MIDI ON" message to play the wavetable at the specified MIDI note frequency. An ADSR envelope was also used to avoid sound clipping due to "NOTE OFF" sound level change. Additionally, the MIDI interface supports Control Change messages to adjust volume or to implement application specific behaviors.

The wavetable implementation utilized two classes I defined. One is the `Wave` structure which is a data representation for waveforms. This class also implements the interpolation function to obtain values between two samples. The second class is `WaveOsc` which is the oscillator outputting each sample. This class implements key features such as frequency adjustment (changes index increment), amplitude adjustment, and interchangeable waveform. The `process()` function is called at the output sample rate to compute each sample.

To implement the anti-aliasing techniques, the Daisy Patch Submodule supports the CMSIS-DSP library. This library was developed to run efficiently on STM32 microcontrollers. The particular available modules in this library is the FIR filter component and the FFT component. The FIR filter component can be used to implement a LPF if anti-aliasing with the oversampling technique. In contrast, the FFT component can be used to bandlimit the wavetable. They have a Real FFT which cuts the computation by half as only the real harmonics are computed. Note that it is important for the inverse FFT to also be supported which this component does.
![Real FFT](https://www.keil.com/pack/doc/CMSIS/DSP/html/RFFT.gif)

# Conclusion/Future Work
From the MATLAB tests significant results can be obtained in improving sound quality. Based on these result and experimentation, I preferred a wavetable implementation with cubic Hermite interpolation as an interpolation technique and bandlimiting with FFT for anti-aliasing technique.
For the future, I would like to eventually implement this wavetable on the Daisy Patch Submodule with the CMSIS DSP library. Once implemented apply a performance test to see how it computationally compares in speed.