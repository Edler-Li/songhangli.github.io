---
title: "8-Bit Microprocessor Core in 65 nm CMOS"
excerpt: "Under Construction · 8-bit accumulator with eight bytes of SRAM, an adder/subtractor and a three-stage left shifter."
collection: portfolio
date: 2026-12-14
role: VLSI Designer · Project
authors:
  - Songhang Li
  - Micheal
institution: Columbia University EE4321 · Digital VLSI · TSMC 65 nm CMOS
read_time: true
status: Under Construction
teaser: /images/projects/ee4321-vlsi-accumulator/core-layout.png
---

<div class="page__meta" style="margin:0 0 1rem;">
  <strong>Under Construction</strong> · Design Project · {{ page.authors | join: ", " }}
</div>

{% include toc %}

# Core Architecture

We designed and laid out an **8-bit microprocessor** with eight bytes of SRAM in TSMC 65 nm CMOS. Three bits of each 6-bit instruction select one of eight operations.

The first clock phase captures the operands. The second writes the selected result back to the accumulator, keeping the previous value stable during arithmetic and shifts.

<div style="margin:1.25em 0;">
  <a href="{{ site.baseurl }}/images/projects/ee4321-vlsi-accumulator/core-schematic.png"><img src="{{ site.baseurl }}/images/projects/ee4321-vlsi-accumulator/core-schematic.png" alt="Top-level schematic showing the SRAM, operand latches, shifter, adder/subtractor and accumulator" style="display:block; width:100%; height:auto;"></a>
</div>

# Layout and Verification

I placed the SRAM on the left and the control logic above the datapath. The core measures **96.285 × 35.465 µm**. Calibre reported **zero DRC violations** across 1,532 checks and an **LVS match**.

<div style="margin:1.25em 0;">
  <a href="{{ site.baseurl }}/images/projects/ee4321-vlsi-accumulator/core-layout.png"><img src="{{ site.baseurl }}/images/projects/ee4321-vlsi-accumulator/core-layout.png" alt="Full accumulator layout through metal 5 with SRAM at left and the eight datapath rows at right" style="display:block; width:100%; height:auto;"></a>
</div>

# Functional Simulation

In UltraSim, the core passed a **28-instruction test** with 11 STORE checks. The Spectre traces show the same results for addition, subtraction and a two-bit left shift, with readbacks of `0x80`, `0x7F` and `0xFC`, respectively.

<div style="margin:1.25em 0;">
  <a href="{{ site.baseurl }}/images/projects/ee4321-vlsi-accumulator/spectre-writeback.png"><img src="{{ site.baseurl }}/images/projects/ee4321-vlsi-accumulator/spectre-writeback.png" alt="Spectre waveforms for cycles 17 through 27 showing the two clocks, instruction, bus and accumulator during arithmetic and writeback" style="display:block; width:100%; height:auto;"></a>
</div>

<!-- **Post-layout timing and power remain unverified.** During conversion, the simulation netlists lost transistor multipliers and left a capacitor reference node floating. -->
