---
title: "NVDLA Convolution MAC (cmac_top) — RTL-to-GDSII ASIC Implementation & Sign-Off"
excerpt: "Full RTL-to-GDSII physical implementation and tapeout sign-off of NVIDIA Deep Learning Accelerator's 32-MAC convolution engine in 45 nm CMOS (504 MHz, 89% utilization, 14.2x FOM improvement, 0 DRC, LVS MATCH)."
collection: portfolio
category: project
order: 0
header:
  teaser: nvdla_cmac_routed.png
---

**Tech Stack:** 45 nm CMOS (`GPDK045`) | SystemVerilog / Verilog | Cadence Genus, Conformal LEC, Innovus, Quantus, Tempus, Pegasus & Xcelium

<div style="display:grid; grid-template-columns:repeat(auto-fit, minmax(250px, 1fr)); gap:1rem; margin:1.25em 0; background:#000; padding:1rem; border-radius:10px;">
  <figure style="margin:0; text-align:center;">
    <img src="/images/nvdla_cmac_placed.png" alt="Placed NVDLA CMAC die colored by submodule" style="width:100%; max-height:320px; object-fit:contain; display:block; margin:0 auto;">
    <figcaption style="margin-top:0.45em; font-size:0.82em; color:#cbd5e1;">Placed design colored by submodule: <code>u_active</code> (red) feeding <code>u_mac_0..3</code> across 252 I/O pins.</figcaption>
  </figure>
  <figure style="margin:0; text-align:center;">
    <img src="/images/nvdla_cmac_routed.png" alt="Final routed NVDLA CMAC GDSII layout in 45nm CMOS" style="width:100%; max-height:320px; object-fit:contain; display:block; margin:0 auto;">
    <figcaption style="margin-top:0.45em; font-size:0.82em; color:#cbd5e1;">Routed 45 nm GDSII layout with M8/M9 power rings &amp; stripes (0 DRC, clean LVS MATCH).</figcaption>
  </figure>
</div>

## Overview

Took NVIDIA Deep Learning Accelerator's **Convolution MAC partition (`cmac_top`)**—comprising **4 parallel MAC cells (32 INT8 multipliers)** with shadow-weight pre-loading and single-cycle active weight swap—from baseline RTL all the way through synthesis, floorplanning, clock-tree synthesis, place-and-route, 3D parasitic extraction, static timing sign-off, physical verification (DRC/LVS), and SDF gate-level power sign-off in **45 nm CMOS (`GPDK045`, slow corner `0.9 V, 125 °C`)** *(UPenn ESE 5700, in collaboration with Riya Bhalgat)*.

- **14.2× Figure-of-Merit (`Area × E_MAC × T_clk`) reduction** vs. baseline (`2.25×10⁵` &rarr; **`1.589×10⁴ µm²·pJ·ns`**) and **3.35× reduction** across physical sign-off iterations.
- **2.47× faster signed-off clock:** Reduced `T_clk` from **4.90 ns (~204 MHz)** to **1.985 ns (~504 MHz)** with **0 setup, hold, and DRV violations** (`+35 ps` setup / `+51 ps` hold official slack).
- **61% core area reduction:** Achieved a **28,355 µm²** core at **89% target utilization** (`4.55 mW` signed-off SDF VCD power, **`0.282 pJ/MAC`**).
- **Clean tapeout sign-off:** **0 DRC violations** across all 562 GPDK045 checks (`96,954` geometries) and **Pegasus LVS + ERC `MATCH`** (`78,725 : 78,725` MOS devices, `26,695 : 26,695` nets).

---

## 1. RTL Architecture & Synthesis Optimization (Genus + Conformal LEC)

Analysis of the baseline 9-cycle `cmac_top` pipeline (1,600 flip-flops, 29 logic levels) revealed that the entire 8-lane `INT8 × INT8` multiply, 18-bit post-multiplier mask, and 8-input adder tree sat in front of `sum_out_d0_d1`, leaving two back-to-back registers (`_d2`, `_d3`) completely unused while wasting 84% of dynamic power inside combinational MAC switching.

<figure style="margin:1.25em auto; text-align:center;">
  <img src="/images/nvdla_cmac_pipeline.png" alt="NVDLA MAC cell pipeline rebalancing and retiming" style="width:100%; max-width:760px; height:auto; display:block; margin:0 auto; border-radius:8px; border:1px solid var(--global-border-color);">
  <figcaption style="margin-top:0.45em; font-size:0.84em; color:var(--global-text-color-light);">MAC cell pipeline progression from baseline single-cycle multiply-add to RTL rebalancing and Genus retiming across internal carry-save rows.</figcaption>
</figure>

- **Dual-Operand Isolation & Fused Carry-Save Tree:** Moved lane validity/non-zero masking (`op_out_pvld`) *ahead* of both 8-bit multiplier inputs and removed the 18-bit post-multiplier AND. This simultaneously stopped toggling on zero/masked lanes (**−90.1% combinational logic power** in synthesis, `2.44` &rarr; `0.24 mW`) and enabled Genus to fuse eight per-lane carry-propagate adders into a **single 64-row carry-save tree** (**−32% to −48% cell area**).
- **Fine-Grained Integrated Clock Gating (97% Gated):** Replaced recirculating feedback muxes across shadow/active weight banks and staging registers with `TLATNTSCA*` ICG cells, gating **97% of all flip-flops**, shrinking max clock fanout from `1,600` to `181`, and cutting register power by **57%**.
- **Wrapper Trimming & 4-Stage MAC Retiming:** Removed redundant stand-alone partition retiming stages (`rt_in`/`rt_out`, saving 500 flops and cutting latency from **9 &rarr; 5 cycles**), enabled 4-stage Genus retiming inside `NV_NVDLA_CMAC_CORE_mac`, and pinned a top-level `out_data_reg[75:0]` outside the retimed block to prevent backward retiming from creating post-CTS `reg2out` violations.
- **Equivalence & Verification:** Verified RTL vs. gate-level netlist equivalence with **Cadence Conformal LEC** (including ICG clock-gating modeling) and multi-seed **Xcelium** simulations across 400-stripe testbenches.

---

## 2. Physical Design: Floorplan, Power Grid, CTS & Routing (Innovus)

- **Dataflow-Driven Floorplan & Pin Plan:** Square `1.0` aspect-ratio die with 252 pins aligned to datapath flow—activations on Left (`Metal3`), weights on Top (`Metal4`), outputs on Right (`Metal3`), and `clk`/`rstn` centered on Bottom (`Metal4`)—eliminating cross-chip flyovers. Scaled target core utilization systematically from **70% (`40,800 µm²`) &rarr; 85% (`33,593 µm²`) &rarr; 89% (`28,355 µm²`)** with **0.00% H/V routing overflow** (88% of signal wirelength on `Metal2–Metal4`).
- **Power Grid & IR-Drop Analysis:** Built dual `Metal8`/`Metal9` core rings (`2.0 µm` width) and `30 µm`-pitch orthogonal `M8`/`M9` stripes over `Metal1` follow-pin rails; analytically and physically verified worst-case static IR drop (VDD drop + VSS bounce) at **0.75 mV (0.084% of 0.90 V $V_{DD}$)**, 60× within the 45 mV budget.
- **Bufferless Inverter-Only Clock-Tree Synthesis:** Because the 84 ICGs already partitioned the sink load into short local clusters, CCOpt closed CTS using **0 clock buffers and only 17–22 `CLKINV*` inverters** (`59 ps` setup skew, `52 ps` hold skew, `100 ps` max transition target), requiring **0 hold-fixing delay buffers**.

<figure style="margin:1.25em auto; text-align:center;">
  <img src="/images/nvdla_cmac_cts.png" alt="CCOpt Clock Tree Debugger view of NVDLA CMAC" style="width:100%; max-width:620px; height:auto; display:block; margin:0 auto; border-radius:8px;">
  <figcaption style="margin-top:0.45em; font-size:0.84em; color:var(--global-text-color-light);">Innovus CCOpt clock tree: 0 buffers, 22 clock inverters (yellow), and 84 ICGs (teal) driving all sinks within a 59 ps skew window.</figcaption>
</figure>

---

## 3. Extraction, Sign-Off STA, DRC/LVS & SDF Gate-Level Power

- **Quantus 3D Parasitic Extraction vs. Innovus RC:** Built `spef_compare.py` to benchmark Innovus post-route SPEF against **Quantus** high-effort 3D field-solver SPEF—quantifying a `+3.9%` total capacitance rise (`12.58` &rarr; `13.07 pF`) and up to **+37% sidewall/fringing capacitance delta** on local `Metal2–Metal3` carry nets (vs. `<11%` resistance delta).
- **Tempus Sign-Off STA Correlation:** Refined extraction temperature, propagated clocks, I/O latency alignment, and SI/OCV settings so local **Tempus** STA correlated within **2 ps hold and 19 ps conservative setup** of official sign-off across all 5 leaderboard tapeout submissions.
- **SDF Gate-Level Timing & Glitch-Power Sign-Off:** Ran multi-seed `-maxdelays` SDF gate-level simulations in **Xcelium** (`3,342/3,342` beats `PASS`) and swept `T_clk` down to first silicon failure, matching Tempus STA path predictions within **~10 ps**. Annotated **100% of routed nets (`10,607 / 10,607`)** from `cmac_gls.vcd` to quantify real SDF adder-tree glitching (`6.4×` higher combinational power than zero-delay RTL VCD).

### Baseline-to-Sign-Off Progression

| Stage / Milestone | Core Area (µm²) | $T_{\text{clk}}$ (ns) | Power (mW) | $E_{\text{MAC}}$ (pJ) | FOM ($\mu\text{m}^2 \cdot \text{pJ} \cdot \text{ns}$) | Relative FOM |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Part 1 Baseline** (9-cycle, syn est.) | 73,101* | 5.200 | 3.647 | 0.593 | $2.25 \times 10^5$ | 14.2× higher |
| **Part 2 Initial Sign-Off** (`UTIL = 0.70`) | 40,800 | 4.900 | 1.740 | 0.266 | $5.325 \times 10^4$ | 3.35× higher |
| **Part 3 Retimed Sign-Off** (`UTIL = 0.85`) | 31,633 | 2.760 | 3.242 | 0.280 | $2.441 \times 10^4$ | 1.54× higher |
| **Part 3 Final Sign-Off** (`UTIL = 0.89`) | **28,355** | **1.985** | **4.552** | **0.282** | **$1.589 \times 10^4$** | **1.00× (Best)** |
