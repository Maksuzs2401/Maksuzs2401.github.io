---
permalink: /
title: "Sujal Makwana"
hide_title: true
wide: true
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<div class="showcase">

  <!-- Recruiter Quick Summary & Direct Links -->
  <section class="showcase-hero">
    <span class="showcase-hero__eyebrow">MSE Electrical Engineering @ University of Pennsylvania</span>
    <h1 class="showcase-hero__title">Digital Hardware, FPGA Accelerators &amp; Mixed-Signal Systems</h1>
    <p class="showcase-hero__bio">
      I build hardware from silicon and RTL up to deployed sensors—focusing on <strong>FPGA accelerators, custom VLSI/ASIC design, and hardware–software co-design</strong>. Before Penn, I engineered an industrial inductive proximity sensor from benchtop circuit to a 600-unit pilot production run at <strong>KMT</strong>, and co-authored two papers on UAV-mounted laser spectroscopy at <strong>IIT Gandhinagar</strong>.
    </p>

    <div class="showcase-hero__actions">
      <a href="/files/CV_sujal_makwana.pdf" class="btn btn--info" target="_blank" rel="noopener">
        <i class="fas fa-file-pdf" aria-hidden="true"></i> Resume / CV (PDF)
      </a>
      <a href="https://github.com/Maksuzs2401" class="btn btn--inverse" target="_blank" rel="noopener">
        <i class="fab fa-github" aria-hidden="true"></i> GitHub
      </a>
      <a href="https://www.linkedin.com/in/sujal-makwana" class="btn btn--inverse" target="_blank" rel="noopener">
        <i class="fab fa-linkedin" aria-hidden="true"></i> LinkedIn
      </a>
      <a href="mailto:sujalm@engineering.upenn.edu" class="btn btn--inverse">
        <i class="fas fa-envelope" aria-hidden="true"></i> sujalm@engineering.upenn.edu
      </a>
    </div>

    <div class="showcase-skills">
      <span class="showcase-skill-tag">RTL-to-GDSII ASIC (Genus, Innovus, Tempus, Pegasus)</span>
      <span class="showcase-skill-tag">SystemVerilog / Verilog</span>
      <span class="showcase-skill-tag">FPGA (Artix-7, UltraScale+)</span>
      <span class="showcase-skill-tag">18nm &amp; 45nm CMOS VLSI</span>
      <span class="showcase-skill-tag">AXI4-Stream &amp; Systolic Arrays</span>
      <span class="showcase-skill-tag">Analog &amp; EMI Shielding</span>
      <span class="showcase-skill-tag">PCB Design &amp; Embedded C</span>
    </div>
  </section>

  <!-- Industry & Research Experience (Media on Rightmost Side) -->
  <section class="showcase-section">
    <div class="showcase-section__header">
      <h2>Industry &amp; Research Experience</h2>
      <span class="showcase-section__sub">Click any card or video for the full engineering writeup</span>
    </div>

    <div class="work-list">
      <!-- KMT Card with Auto-Playing Field Test Video on the Right -->
      <article class="work-card">
        <div class="work-card__body">
          <div class="work-card__meta">
            <span class="work-card__role-badge">R&amp;D Engineer • KMT</span>
            <span>Jul 2025 – Jul 2026</span>
          </div>
          <h3 class="work-card__title">
            <a href="/portfolio/kmt-proximity-sensor/">Inductive Proximity Sensor &amp; PLC Logic Converter</a>
          </h3>
          <p class="work-card__summary">
            End-to-end product design of a 24 V industrial inductive proximity sensor (7 mm range) and an inline NPN/PNP NO/NC PLC logic converter module.
          </p>
          <ul class="work-card__bullets">
            <li>Designed Colpitts LC oscillator, LM393 comparator stage, and custom grounded Faraday shield that eliminated touch-induced housing EMI.</li>
            <li>Proved <strong>12M+ switching cycles</strong> over 5 days with zero failures on a custom Arduino/EEPROM endurance rig; led <strong>600-unit pilot run</strong> &amp; QC setup.</li>
          </ul>
          <div class="work-card__footer">
            <div class="work-card__metrics">
              <span class="metric-chip">12M+ Cycles • 0 Failures</span>
              <span class="metric-chip">600-Unit Pilot Run</span>
            </div>
            <span class="work-card__cta">View Full Project &rarr;</span>
          </div>
        </div>

        <div class="work-card__media">
          <video autoplay loop muted playsinline preload="auto" poster="/images/sensormodule.jpeg">
            <source src="/files/sensor_field_testing.mp4" type="video/mp4">
            <img src="/images/sensormodule.jpeg" alt="KMT Inductive Proximity Sensor">
          </video>
          <span class="work-card__media-badge"><i class="fas fa-play" aria-hidden="true"></i> Live Field Test • Click to Open</span>
        </div>
      </article>

      <!-- Photonic Sensors Lab UAV Card with Payload Image on the Right -->
      <article class="work-card">
        <div class="work-card__body">
          <div class="work-card__meta">
            <span class="work-card__role-badge">Research Assistant • IIT Gandhinagar</span>
            <span>May 2024 – Aug 2024</span>
          </div>
          <h3 class="work-card__title">
            <a href="/portfolio/psl/">UAV-Mountable DFB Laser Water-Vapor Sensing System</a>
          </h3>
          <p class="work-card__summary">
            Airborne 1392 nm tunable diode laser spectroscopy payload and MCU-controlled laser-driver protection hardware at the Photonic Sensors Lab.
          </p>
          <ul class="work-card__bullets">
            <li>Engineered the transition from a benchtop WMS setup to a compact hexacopter payload (Raspberry Pi, PicoScope, 4G telemetry, multi-rail power).</li>
            <li>Built a 16-bit ADC current-sensing + latching MOSFET protection circuit (115 mA trip) and conducted 100 ft flight trials, yielding <strong>2 co-authored papers</strong>.</li>
          </ul>
          <div class="work-card__footer">
            <div class="work-card__metrics">
              <span class="metric-chip">1392 nm DFB Laser</span>
              <span class="metric-chip">100 ft UAV Flight Trials</span>
            </div>
            <span class="work-card__cta">View Full Project &rarr;</span>
          </div>
        </div>

        <div class="work-card__media">
          <img src="/images/uav-day.jpeg" alt="Hexacopter-mounted DFB laser water-vapor sensing payload">
          <span class="work-card__media-badge"><i class="fas fa-camera" aria-hidden="true"></i> UAV Payload • Click to Open</span>
        </div>
      </article>
    </div>
  </section>

  <!-- Publications Summary -->
  <section class="showcase-section">
    <div class="showcase-section__header">
      <h2>Publications</h2>
      <a href="/publications/" class="showcase-section__sub">View Publications Page &rarr;</a>
    </div>

    <div class="pub-compact-list">
      <div class="pub-compact-item">
        <p>
          S. De, <strong>S. Makwana</strong>, H. Meisheri, and A. L. Chakraborty, &ldquo;A hexacopter-mounted automated 1f WMS system for vertically-resolved measurement of ambient water vapour,&rdquo;
        </p>
        <span class="pub-compact-venue">16th International Conference on Photonics 2024, IIT Kharagpur (Invited)</span>
      </div>

      <div class="pub-compact-item">
        <p>
          S. De, D. Paul, <strong>S. Makwana</strong>, H. Meisheri, K. T. V. Grattan, and A. L. Chakraborty, &ldquo;Vehicle-mounted and hexacopter-mounted ambient water vapour measurement using the R1f/&Delta;I1 WMS technique applied to a 1392 nm DFB laser,&rdquo;
        </p>
        <span class="pub-compact-venue">IEEE Sensors Journal (Under Review)</span>
      </div>
    </div>
  </section>

  <!-- Course & Hardware Architecture Projects -->
  <section class="showcase-section">
    <div class="showcase-section__header">
      <h2>Hardware Architecture, VLSI &amp; FPGA Projects</h2>
      <span class="showcase-section__sub">Click any project card for details</span>
    </div>

    <div class="projects-grid">
      <!-- Project 1: NVDLA CMAC RTL-to-GDSII ASIC -->
      <article class="project-card">
        <div class="project-card__media">
          <div class="project-card__dual-dies">
            <img src="/images/nvdla_cmac_placed.png" alt="NVDLA CMAC Placed Submodule Floorplan">
            <img src="/images/nvdla_cmac_routed.png" alt="NVDLA CMAC Routed 45nm GDSII Layout">
          </div>
        </div>
        <div class="project-card__body">
          <div class="project-card__metrics">
            <span class="metric-chip">45 nm CMOS (GPDK045)</span>
            <span class="metric-chip">504 MHz (1.985 ns)</span>
            <span class="metric-chip">14.2× Better FOM</span>
            <span class="metric-chip">0 DRC • LVS MATCH</span>
          </div>
          <h3 class="project-card__title">
            <a href="/portfolio/nvdla-cmac-asic/">NVDLA Convolution MAC (cmac_top) — RTL-to-GDSII ASIC &amp; Sign-Off</a>
          </h3>
          <ul class="project-card__bullets">
            <li>Fused 64-row carry-save tree + dual-operand isolation (−90% logic power), 97% ICG clock gating, wrapper trimming (9 &rarr; 5 cycles), and 4-stage MAC retiming in Genus/LEC.</li>
            <li>Compacted to 89% utilization (28,355 &mu;m&sup2;, 0.75 mV IR drop, inverter-only CTS), closing at 1.985 ns (0.282 pJ/MAC) across Innovus, Quantus, Tempus, Pegasus &amp; Xcelium SDF-GLS.</li>
          </ul>
          <span class="project-card__cta">Full RTL-to-GDSII Sign-Off Breakdown &rarr;</span>
        </div>
      </article>

      <!-- Project 2: SRAM-Based 4-bit MAC -->
      <article class="project-card">
        <div class="project-card__media">
          <img src="/images/layout_sram.png" alt="Custom 18nm TSMC 6T SRAM Macro Layout in Cadence Virtuoso">
        </div>
        <div class="project-card__body">
          <div class="project-card__metrics">
            <span class="metric-chip">18 nm TSMC</span>
            <span class="metric-chip">16×4 6T SRAM</span>
            <span class="metric-chip">Cadence Virtuoso</span>
          </div>
          <h3 class="project-card__title">
            <a href="/portfolio/sram-mac-accelerator/">SRAM-Based 4-bit MAC Accelerator</a>
          </h3>
          <ul class="project-card__bullets">
            <li>Laid out a custom 16×4 6T SRAM macro with row decoders and sense amplifiers; verified via SNM characterization and logical-effort timing closure.</li>
            <li>Designed a transistor-level 4-bit MAC (4×4 unsigned multiplier, 12-bit accumulator, FSM sequencer) for 16-element dot products.</li>
          </ul>
          <span class="project-card__cta">Project Details &rarr;</span>
        </div>
      </article>

      <!-- Project 3: FPGA NASDAQ ITCH 5.0 Feed Handler & Level-1 Order Book -->
      <article class="project-card">
        <div class="project-card__media">
          <video autoplay loop muted playsinline preload="metadata" poster="/images/itch_setup.jpeg">
            <source src="/files/itch_bbosetup.mp4" type="video/mp4">
            <img src="/images/itch_setup.jpeg" alt="DE10-Nano Cyclone V and Raspberry Pi 4B ITCH 5.0 Setup">
          </video>
          <span class="work-card__media-badge"><i class="fas fa-play" aria-hidden="true"></i> Live DE10-Nano Silicon</span>
        </div>
        <div class="project-card__body">
          <div class="project-card__metrics">
            <span class="metric-chip">Cyclone V @ 133.3 MHz</span>
            <span class="metric-chip">133 ns Min • 207 ns p50</span>
            <span class="metric-chip">200k AAPL • 0 Mismatches</span>
          </div>
          <h3 class="project-card__title">
            <a href="/portfolio/fpga-itch-orderbook/">FPGA NASDAQ ITCH 5.0 Feed Handler &amp; Level-1 Order Book</a>
          </h3>
          <ul class="project-card__bullets">
            <li>Gray-coded FWFT CDC FIFO + 1-byte/clk ITCH 5.0 parser feeding M10K XOR-shift order/price hash tables (Knuth Algorithm R delete) and Top-16 sorted register BBO ladders.</li>
            <li>Verified live across 200,000 real <code>AAPL</code> orders streamed from Raspberry Pi 4B (<code>/dev/gpiomem</code>) to DE10-Nano silicon (+0.309 ns 4-corner slack, MTBF &gt; 1B yrs).</li>
          </ul>
          <span class="project-card__cta">Live Silicon Video &amp; Architecture &rarr;</span>
        </div>
      </article>

      <!-- Project 2: Systolic-Array GEMM -->
      <article class="project-card">
        <div class="project-card__media">
          <img src="/images/systolic_array.png" alt="Vivado Pblock Floorplan for 16x16 INT8 Systolic-Array GEMM Accelerator">
        </div>
        <div class="project-card__body">
          <div class="project-card__metrics">
            <span class="metric-chip">200 MHz (WNS +1.19 ns)</span>
            <span class="metric-chip">256 DSP48E2</span>
            <span class="metric-chip">103 Cycles/Tile</span>
          </div>
          <h3 class="project-card__title">
            <a href="/portfolio/systolic-gemm-accelerator/">Systolic-Array GEMM Accelerator</a>
          </h3>
          <ul class="project-card__bullets">
            <li>16×16 INT8 systolic array (256 PEs, 32-bit accumulation) with row-parallel load and diagonal-skew feed completing a 16×16 tile in 103 cycles.</li>
            <li>AXI4-Stream wrapper (256-bit in, 512-bit out) with stall backpressure; closed timing at 200 MHz via manual Pblock (5.9K LUTs, 23K regs).</li>
          </ul>
          <span class="project-card__cta">Project Details &rarr;</span>
        </div>
      </article>

      <!-- Project 3: Smith-Waterman AXI-Stream -->
      <article class="project-card">
        <div class="project-card__media">
          <!-- Replace src with your PE architecture / waveform screenshot in /images/ -->
          <img src="/images/placeholders/smith-waterman-placeholder.svg" alt="Smith-Waterman AXI-Stream Accelerator">
        </div>
        <div class="project-card__body">
          <div class="project-card__metrics">
            <span class="metric-chip">100 MHz</span>
            <span class="metric-chip">1.6 GCUPS Peak</span>
            <span class="metric-chip">86-Cycle Latency</span>
          </div>
          <h3 class="project-card__title">
            <a href="/portfolio/smith-waterman-accelerator/">Smith-Waterman AXI-Stream Accelerator</a>
          </h3>
          <ul class="project-card__bullets">
            <li>Adapted systolic array topology with custom local-alignment PEs and 2-bit traceback pointers using 2-bit base encoding and 8-bit signed scores.</li>
            <li>Register-only storage (0 DSPs, 0 BRAM, 15K LUTs) and single-cycle 64-bit dual-sequence input achieving 0.30 GCUPS sustained / 1.6 peak.</li>
          </ul>
          <span class="project-card__cta">Project Details &rarr;</span>
        </div>
      </article>

      <!-- Project 4: FPGA CNN for ECG -->
      <article class="project-card">
        <div class="project-card__media">
          <!-- Replace src with your Artix-7 implementation / pipeline screenshot in /images/ -->
          <img src="/images/placeholders/ecg-cnn-placeholder.svg" alt="FPGA-Based CNN Accelerator for ECG Arrhythmia Classification">
        </div>
        <div class="project-card__body">
          <div class="project-card__metrics">
            <span class="metric-chip">Artix-7 @ 100 MHz</span>
            <span class="metric-chip">229 DSPs • 24 BRAMs</span>
            <span class="metric-chip">INT8 1D-CNN</span>
          </div>
          <h3 class="project-card__title">
            <a href="/portfolio/ecg-cnn-accelerator/">FPGA-Based CNN Accelerator for ECG Classification</a>
          </h3>
          <ul class="project-card__bullets">
            <li>Streaming INT8 1D-CNN RTL (3 conv layers, dense, argmax; 187-sample input, 5 arrhythmia classes) with line buffers and time-multiplexed DSP MACs.</li>
            <li>Closed timing at 100 MHz on Artix-7 (24.9K LUTs, 229/240 DSPs) with quantized weights initialized in on-chip Block RAMs.</li>
          </ul>
          <span class="project-card__cta">Project Details &rarr;</span>
        </div>
      </article>
    </div>
  </section>

</div>
