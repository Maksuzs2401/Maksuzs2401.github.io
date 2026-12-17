---
title: "FPGA-Based CNN Accelerator for ECG Arrhythmia Classification"
excerpt: "Streaming INT8 1D-CNN hardware accelerator on Artix-7 FPGA closing timing at 100 MHz across 229 DSPs."
collection: portfolio
category: project
order: 4
header:
  teaser: placeholders/ecg-cnn-placeholder.svg
---

**Tech Stack:** SystemVerilog | Xilinx Artix-7 | Hardware/Software Co-Design | INT8 Quantized CNN

<!-- Replace the image src below with your Artix-7 implementation / CNN pipeline screenshot in /images/ -->
<img src="/images/placeholders/ecg-cnn-placeholder.svg" alt="FPGA-Based CNN Accelerator for ECG Arrhythmia Classification" style="max-width:600px; width:100%; height:auto; display:block; margin:1.25em auto; border-radius:8px;">

## Overview

Designed the full RTL for a streaming **INT8 1D-CNN hardware accelerator** targeting real-time 5-class **ECG arrhythmia classification** (187-sample input window) on an **Artix-7 FPGA**.

## Architecture & Co-Design

- **Streaming 1D-CNN Pipeline:** Implemented 3 convolutional layers, a dense layer, and argmax classification using line-buffer convolution, time-multiplexed DSP MAC arrays, streaming max-pooling, and saturating requantization.
- **Hardware/Software Co-Design:** Collaborated with an ML partner who trained the model and exported quantized INT8 weights used to initialize on-chip Block RAMs (BRAMs).
- **Post-Implementation Results:** Closed timing at **100 MHz** post-implementation on Xilinx Artix-7 (**24.9K LUTs, 229 of 240 DSPs, 24 BRAMs**); verified at module level and end-to-end in simulation against known test vectors (validation with trained weights in progress).
