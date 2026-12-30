---
title: "FPGA NASDAQ TotalView-ITCH 5.0 Feed Handler & Hardware Level-1 Order Book"
excerpt: "Deterministic SystemVerilog NASDAQ ITCH 5.0 market-data parser and Level-1 BBO order book on Intel Cyclone V FPGA (133.33 MHz, 133 ns min / 207 ns p50 physical wire-to-wire latency, 200,000 live AAPL orders verified with 0 mismatches)."
collection: portfolio
category: project
order: 3
header:
  teaser: itch_setup.jpeg
---

**Tech Stack:** SystemVerilog | Intel Cyclone V SoC FPGA (`5CSEBA6U23I7`, Terasic DE10-Nano) | Quartus Prime & TimeQuest STA | C (`/dev/gpiomem`) & Python on Raspberry Pi 4B | Icarus Verilog

<div style="margin: 1rem 0 1.25rem;">
  <a href="https://github.com/Maksuzs2401/FPGA-ITCH5.0-Orderbook" class="btn btn--info" target="_blank" rel="noopener">
    <i class="fab fa-github" aria-hidden="true"></i> View GitHub Repository &amp; RTL Source
  </a>
</div>

## Live Silicon Demo (DE10-Nano Cyclone V &harr; Raspberry Pi 4B)

<figure style="margin:1.25em auto; text-align:center;">
  <video controls autoplay loop muted playsinline preload="metadata" poster="/images/itch_setup.jpeg"
         style="width:100%; max-width:680px; height:auto; display:block; margin:0 auto; border-radius:8px; background:#000;">
    <source src="/files/itch_bbosetup.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
  <figcaption style="margin-top:0.5em; font-size:0.85em; color:var(--global-text-color-light);">Live hardware stream of real NASDAQ ITCH 5.0 <code>AAPL</code> orders from a Raspberry Pi 4B over a 26-wire source-synchronous GPIO bus into the DE10-Nano Cyclone V FPGA maintaining the Level-1 Best Bid / Best Offer in real time.</figcaption>
</figure>

## Overview

Designed and verified a deterministic, synthesizable SystemVerilog **NASDAQ TotalView-ITCH 5.0 market-data feed handler and Level-1 Best Bid / Best Offer (BBO) hardware order book** deployed on a **Terasic DE10-Nano (`5CSEBA6U23I7` Cyclone V FPGA)** and driven live over an 8-bit source-synchronous parallel GPIO bus by a **Raspberry Pi 4B** C `/dev/gpiomem` exchange streamer.

- **200,000 / 200,000 Real `AAPL` Orders Verified (`0` Mismatches):** Bit-exact Level-1 BBO parity across `6,247,743` framed ITCH 5.0 bytes (`12302019.NASDAQ_ITCH50`) in both RTL simulation and physical Cyclone V silicon.
- **Physical Wire-to-Wire Latency (`RPi GPIO → FPGA → RPi GPIO`):** **`133 ns` min** &middot; **`207 ns` p50 (median)** &middot; **`226 ns` p90/p99 (`19 ns` jitter)** &middot; **`52.5 ns` core fast path**.
- **Multicorner Timing & CDC Safety:** Closed at **`133.33 MHz`** (`7.500 ns` PLL clock) with **`+0.309 ns` worst-case setup slack** and **`0.000 ns` TNS** across all 4 voltage/temperature corners, and **CDC metastability MTBF &gt; 1 Billion Years**.
- **Compact On-Chip Footprint:** **`5,327 / 41,910` ALMs (`13%`)**, **`5,829` registers**, **`3,751,936` M10K BRAM bits (`66%`)**, and **`0` DSPs**.

---

## System Architecture & Hardware Dataflow

<figure style="margin:1.25em auto; text-align:center;">
  <img src="/images/itch_architecture.png" alt="FPGA NASDAQ ITCH 5.0 Feed Handler and Level-1 Order Book Architecture" style="width:100%; max-width:780px; height:auto; display:block; margin:0 auto; border-radius:8px; border:1px solid var(--global-border-color); background:#fff;">
  <figcaption style="margin-top:0.5em; font-size:0.85em; color:var(--global-text-color-light);">End-to-end hardware pipeline from source-synchronous CDC ingestion and line-rate ITCH 5.0 parsing to M10K hash-table order/price tracking and Top-16 register BBO ladders.</figcaption>
</figure>

1. **Native `/dev/gpiomem` Exchange Streamer (`rpi_itch_fast.c`):** Preloads framed NASDAQ ITCH 5.0 packets into Raspberry Pi 4B RAM and blasts bytes over an 8-bit source-synchronous parallel bus (`w_data[7:0]`, `w_en`, `wclk`) while honoring FPGA `w_almost_full` backpressure.
2. **Gray-Coded FWFT Clock-Domain Crossing (`async_fifo.sv`):** `512 × 8-bit` M10K BRAM asynchronous FIFO with Gray-coded 2-FF pointer synchronizers and First-Word Fall-Through (FWFT) output crossing safely from `wclk` into the `133.33 MHz` `core_clk` domain.
3. **Line-Rate Protocol Parser (`itch_parser.sv`):** 3-state FSM (`S_LEN_HI` &rarr; `S_LEN_LO` &rarr; `S_PAYLOAD`) processing 1 byte/clock, filtering in hardware for `TARGET_LOCATE = 16'd13` (`AAPL`), decoding book-modifying messages (`A`, `F`, `E`, `C`, `X`, `D`, `U`), and emitting a packed 195-bit `itch_event_t` struct with zero extra mux latency.
4. **Modular Level-1 Order Book (`layer_1.sv`):**
   - **Open-Order & Price-Level M10K Hash Tables (`order_table.sv`, `price_table.sv ×2`):** `32K × 90-bit` open-order table (68% peak load) plus `8K × 65-bit` Bid and `4K × 65-bit` Ask price tables indexed by 1-LUT-level XOR-shift hashes, 2-stage pipelined M10K reads, parallel dual-bank launches, and **tombstone-free deletion (Knuth Algorithm R)** to prevent probe-chain degradation over 200k events.
   - **Top-16 Sorted Register Ladder + Exactness Bound (`top_k_ladder.sv ×2`):** 2-stage pipelined (`PREP` 16× 32-bit parallel comparators &rarr; `APPLY` boolean shift mux) sorted register cache tracking `max_uncached_bid` / `min_uncached_ask` bounds; triggers automatic BRAM refill scans on `< 0.06%` of events (`76` bid / `51` ask refills across 200,000 updates) for exact BBO maintenance.
5. **1-Cycle Hardware Trigger & Readback (`itch_bbo_top.sv`):** Latches the 128-bit BBO snapshot (`{ask_qty, ask_px, bid_qty, bid_px}`), exposes a `16:1` byte readback mux (`bbo_sel[3:0]`), and fires 1-cycle `bbo_strobe` and tight-spread `trade_trigger` (`ask_px - bid_px <= $0.0200`) pulses.

---

## 4-Generation Silicon Latency Optimization Progression

Measured physically wire-to-wire (`RPi GPIO out → jumper wires → DE10-Nano Cyclone V → RPi GPIO in`) across 25,000 live `AAPL` orders (`3,443` timed BBO transitions, `0` mismatches):

| Generation | FPGA Clock & Architecture | Min | p50 (Median) | p90 | p99 | Mean | Core Fast Path |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Gen 1** | `50 MHz` board clock, 11-clk serial | 226 ns | 411 ns | 485 ns | 614 ns | 669.9 ns | 220.0 ns |
| **Gen 2** | `100 MHz` PLL, 11-clk serial (`+0.680 ns` slack) | 133 ns | 263 ns | 282 ns | 337 ns | 384.7 ns | 110.0 ns |
| **Gen 3** | `120 MHz` PLL, 8-clk parallel (`+0.025 ns` slack) | 160 ns | 215 ns | 216 ns | 290 ns | 309.8 ns | 66.7 ns |
| **Gen 4** | **`133.33 MHz` PLL**, parallel + fast-bypass emit | **133 ns** | **207 ns** | **226 ns** | **226 ns** | **282.0 ns** | **52.5 ns** |

<figure style="margin:1.25em auto; text-align:center;">
  <img src="/images/itch_setup.jpeg" alt="DE10-Nano Cyclone V and Raspberry Pi 4B Hardware Bench Setup" style="width:100%; max-width:620px; height:auto; display:block; margin:0 auto; border-radius:8px;">
  <figcaption style="margin-top:0.5em; font-size:0.85em; color:var(--global-text-color-light);">Terasic DE10-Nano (Intel Cyclone V) wired to Raspberry Pi 4B over 3.3V LVTTL GPIO header <code>JP1</code>.</figcaption>
</figure>
