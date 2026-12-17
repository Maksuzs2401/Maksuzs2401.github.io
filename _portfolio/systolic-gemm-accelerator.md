---
title: "Systolic-Array GEMM Accelerator"
excerpt: "16x16 INT8 systolic array (256 PEs on DSP48E2) with AXI4-Stream wrapper closing timing at 200 MHz."
collection: portfolio
category: project
order: 2
header:
  teaser: placeholders/systolic-gemm-placeholder.svg
---

**Tech Stack:** SystemVerilog | Xilinx Vivado | DSP48E2 | AXI4-Stream | Floorplanning (Pblock)

<!-- Replace the image src below with your Vivado Pblock floorplan / simulation screenshot in /images/ -->
<img src="/images/placeholders/systolic-gemm-placeholder.svg" alt="Systolic-Array GEMM Accelerator" style="max-width:600px; width:100%; height:auto; display:block; margin:1.25em auto; border-radius:8px;">

## Overview

Architected and implemented a **16×16 INT8 systolic-array General Matrix Multiply (GEMM) accelerator** on Xilinx FPGA with 32-bit accumulation and a streaming AXI4-Stream interface.

## Architecture & Implementation

- **256-PE Systolic Array:** 16×16 INT8 processing elements mapped one-per-DSP48E2 with 32-bit accumulation, row-parallel weight/input loading, and a diagonal-skew feed network.
- **103-Cycle Tile Latency:** Completes a full 16×16 matrix tile in **103 cycles** (16 load, 71 compute, 16 store).
- **AXI4-Stream Wrapper & Backpressure:** 256-bit input bus and 512-bit output rows with full backpressure handling that freezes the output serializer cleanly when downstream stalls.
- **200 MHz Timing Closure:** Closed timing at **200 MHz** with zero failing endpoints (**WNS +1.19 ns**) using a manual Pblock floorplan (**5.9K LUTs, 23K registers, 256 DSPs**).
