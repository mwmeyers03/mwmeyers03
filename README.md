# Michael Meyers

Electrical engineer working on electronics test, mixed-signal boards and signal processing. I like experiments where the schematic, the math and the measurement can be checked against each other.

[**Inspect all four mixer PCBs**](https://mwmeyers03.github.io/#board-analog) · [**Browse the engineering notes**](https://mwmeyers03.github.io/notes/) · [**Résumé**](https://github.com/mwmeyers03/Resume/blob/main/Michael-Meyers-Resume.pdf)

## Follow one audio channel

I led PCB layout for our eight-channel UCF mixer. Open the [analog front end](https://mwmeyers03.github.io/#board-analog), choose **AIN_1** and follow the signal from U16 across the ribbon connector to the [converter board](https://mwmeyers03.github.io/#board-adc). Flip the [DSP board](https://mwmeyers03.github.io/#board-dsp) to see the underside headers or separate the copper layers on the [power board](https://mwmeyers03.github.io/#board-power).

## Three experiments to try

**1. What can you hear in 50 milliseconds?**  
Two stable echo filters can produce identical first samples yet take very different times to decay. [Follow the counterexample](https://github.com/mwmeyers03/echo-identifiability) or [inspect how a quiet interval can estimate noise](https://github.com/mwmeyers03/echo-identifiability/blob/main/docs/calibration.md).

**2. What if a receiver samples late?**
With the same 200,000 bits at 8 dB, the simulated receiver counted 44 errors at the sampling center and 3,403 a quarter symbol late. [Move the sample point](https://mwmeyers03.github.io/#project-qpsk) or [check the finite-pulse derivation and run the sweep](https://github.com/mwmeyers03/QPSK-Baseband-Transceiver-Sim/blob/main/TIMING.md).

[![Receiver timing sweep comparing predicted and simulated bit error rates](https://raw.githubusercontent.com/mwmeyers03/QPSK-Baseband-Transceiver-Sim/main/timing.png)](https://github.com/mwmeyers03/QPSK-Baseband-Transceiver-Sim)

**3. What changes when you move a filter cutoff?**  
[Open the audio studio](https://mwmeyers03.github.io/AcousticLens-WebDSP/), play the reference tones and compare low-pass and high-pass responses. Export the taps and inspect the measured spectrum. [Read the DSP implementation](https://github.com/mwmeyers03/AcousticLens-WebDSP).

## From bench data to models

| Question | Reproducible starting point |
|---|---|
| Do the mixer's printed voltage pairs reproduce its reported SNR? | [Ten-trial measurement audit](https://mwmeyers03.github.io/notes/mixer.html) |
| Does a room model learn different decay rates in different frequency bands? | [Octave targets and archived evaluation](https://github.com/mwmeyers03/RIR_Project/blob/master/study/METHODS.md) |
| How do outliers change pose estimation? | [Interactive camera geometry](https://mwmeyers03.github.io/notes/camera.html) |
| How should firmware react to a clock fault or a sensor near a threshold? | [MSP430 timing workshop fork](https://github.com/mwmeyers03/embedded_skills_series_1) · [Irrigation controller fork](https://github.com/mwmeyers03/garduino) |

I also maintain a [local-first planning calculator](https://github.com/mwmeyers03/networth-tracker) that compares household cash flows on matched market paths. Its public examples use synthetic data.
