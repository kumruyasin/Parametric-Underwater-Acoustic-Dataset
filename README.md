# Experimental Dataset of Parametrically Generated Wideband Pulsed and Coded Signals for Underwater Acoustics

## Overview

This repository contains experimental underwater acoustic data acquired in a laboratory test tank. The dataset includes wideband pulsed and coded signals generated through nonlinear self-demodulation using a parametric array. Measurements cover various difference frequencies, pulse durations, chip signal durations, and code lengths.

## Experimental Setup

Measurements were performed in a laboratory test tank filled with fresh water. A transmitting transducer was positioned at one end of the tank and driven by a signal generator and a power amplifier. The excitation waveforms were designed using arbitrary waveform generation software and downloaded to the signal generator.

Two hydrophones were used to measure the acoustic pressure signals: a needle hydrophone for the primary acoustic field and a D/140/H hydrophone for the secondary acoustic field. The signals received by the D/140/H hydrophone were conditioned using a low-noise amplifier. All measurements were recorded using a digital oscilloscope.

A detailed description of the experimental setup is available in [arXiv:2501.11974](https://arxiv.org/abs/2501.11974).

## Dataset Description

Square-root amplitude modulation was applied to an 855 kHz carrier to generate difference-frequency signals through nonlinear self-demodulation.

The following experimental parameters were investigated:

- **Difference frequencies:** 10, 20, 40, and 80 kHz.
- **Pulse durations:** 0.5, 1, 2, 4, and 8 cycles.
- **Chip signal durations:** 0.5, 1, 2, 4, and 8 cycles/chip.
- **Code lengths:** 2, 4, and 8 chips.
- **Coding sequence:** Complementary Golay sequences.

For each experimental configuration, measurements were performed in both the primary and secondary acoustic fields. The primary field signal was first measured using the needle hydrophone. Subsequently, the needle hydrophone was removed from the water, and the difference-frequency signal was measured using the D/140/H hydrophone.

## Dataset Access

The experimental dataset is organized into separate folders according to signal type and measurement configuration. Each folder contains a README document explaining the file naming conventions, experimental parameters, and contents of the recorded data. Researchers are encouraged to consult these documents before analyzing the data.

The experimental dataset is available at [Insert dataset link].

## Contact

For questions regarding the dataset, please contact the corresponding author: Dr. Yasin Kumru (yasin@ee.bilkent.edu.tr).
