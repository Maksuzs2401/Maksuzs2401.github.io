---
title: "Smith-Waterman AXI-Stream Accelerator"
excerpt: "Low-latency systolic DNA sequence aligner achieving 86-cycle latency per 16-base alignment (1.6 GCUPS peak) at 100 MHz."
collection: portfolio
category: project
order: 3
header:
  teaser: placeholders/smith-waterman-placeholder.svg
---

**Tech Stack:** SystemVerilog | Xilinx Vivado | AXI4-Stream | Hardware Architecture

<!-- Replace the image src below with your PE architecture / waveform screenshot in /images/ -->
<img src="/images/placeholders/smith-waterman-placeholder.svg" alt="Smith-Waterman AXI-Stream Accelerator" style="max-width:600px; width:100%; height:auto; display:block; margin:1.25em auto; border-radius:8px;">

## Overview

Adapted a systolic-array topology into a high-throughput **Smith-Waterman local sequence alignment accelerator** with an AXI4-Stream interface, trading I/O width and register-only storage for ultra-low latency.

## Design Choices & Results

- **Custom Smith-Waterman PE:** Replaced standard MAC units with specialized processing elements computing `max(diagonal + match/mismatch, up + gap, left + gap, 0)` alongside a 2-bit traceback pointer.
- **Latency-Focused Datapath:** Used 2-bit DNA base encoding, 8-bit signed scores (max +32 for 16 bases), register-only storage (zero BRAM), and a 64-bit input bus that loads both sequences in a single cycle (94.7% I/O utilization in standalone build).
- **Performance & Area:** Achieved **86-cycle latency** per 16-base alignment (**0.30 GCUPS sustained, 1.6 GCUPS peak**), meeting timing at **100 MHz** using **15K LUTs** and **0 DSPs / 0 BRAM**.
