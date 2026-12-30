---
title: "SRAM-Based 4-bit MAC Accelerator"
excerpt: "Custom 16x4 6T SRAM macro and transistor-level 4-bit Multiply-Accumulate (MAC) accelerator in 18 nm TSMC technology."
collection: portfolio
category: project
order: 2
header:
  teaser: layout_sram.png
---

**Tech Stack:** 18 nm TSMC | Cadence Virtuoso | Custom VLSI Layout | SNM & Logical-Effort Timing Closure

<figure style="margin:1.25em auto; text-align:center;">
  <img src="/images/layout_sram.png" alt="Custom 16x4 6T SRAM Macro Layout in 18 nm TSMC" style="width:100%; max-width:760px; height:auto; display:block; margin:0 auto; border-radius:8px; background:#000;">
  <figcaption style="margin-top:0.5em; font-size:0.85em; color:var(--global-text-color-light);">Custom 6T SRAM macro layout in 18 nm TSMC technology (Cadence Virtuoso).</figcaption>
</figure>

## Overview

Designed and laid out a custom **16×4 6T SRAM macro** integrated with a **transistor-level 4-bit Multiply-Accumulate (MAC) accelerator** in **18 nm TSMC technology** to compute 16-element dot products.

## Key Highlights

- **Custom 16×4 6T SRAM Macro:** Full custom layout in 18 nm TSMC with row decoders and sense amplifiers.
- **Validation & Timing Closure:** Verified cell stability and macro performance through Static Noise Margin (SNM) characterization and logical-effort timing closure.
- **Transistor-Level 4-bit MAC Datapath:** Integrated a custom 4×4 unsigned multiplier, a 12-bit accumulator, and a finite state machine (FSM) sequencer to execute 16-element dot products.
