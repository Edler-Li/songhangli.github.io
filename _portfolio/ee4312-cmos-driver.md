---
title: "Two-Stage CMOS Oscilloscope Driver"
excerpt: "A gain-of-two driver for a 1 MΩ ∥ 20 pF oscilloscope input. In simulation, it achieved 9.77 MHz bandwidth and 58 ns settling at 2.58 mW."
collection: portfolio
date: 2026-12-17
role: Analog IC Design and Simulation
institution: Columbia University EE4312 · Analog Electronic Circuits · Fall 2026 · TSMC 25nm CMOS
read_time: true
status: Under Construction
authors:
  - Songhang Li
  - Mahmoud Abdullah
teaser: /images/projects/ee4312-cmos-driver/ota_final.png
---

{% if page.authors %}
<div class="page__meta" style="margin: 0 0 1rem 0;">
  <strong>Under Construction</strong> · Design Project · 
  <strong>Authors:</strong> {{ page.authors | join: ", " }}
</div>
{% endif %}

{% include toc %}

# Project Overview

We designed a **gain-of-two CMOS driver** for a **1 MΩ ∥ 20 pF** oscilloscope input. In Cadence Spectre simulations at 27 °C with ±1.25 V supplies, the driver achieved a calibrated DC gain of **1.998 V/V**.

We sized the NMOS input pair and PMOS common-source stage for g<sub>m</sub>/I<sub>D</sub> ≈ 10 V⁻¹. Of the four channel lengths we tested, **0.96 µm** was the shortest with an estimated unloaded gain above our 66 dB target.

<div style="width:100%; margin:1.25em 0;">
  <a href="{{ site.baseurl }}/images/projects/ee4312-cmos-driver/ota_final.png" style="display:block; overflow:hidden;">
    <img src="{{ site.baseurl }}/images/projects/ee4312-cmos-driver/ota_final.png" alt="Cadence schematic of the two-stage CMOS OTA, series RC compensation and oscilloscope load" style="display:block; width:164%; max-width:none; height:auto; margin:0 0 0 -32%;">
  </a>
  <p style="margin:0.45em 0 0; text-align:center; font-size:0.85em;"><em>Two-stage OTA with the oscilloscope load.</em> <a href="{{ site.baseurl }}/images/projects/ee4312-cmos-driver/tb_final.png">View the test bench</a></p>
</div>

# Bandwidth and Stability

With 8 pF of Miller compensation, the driver had a 75.9° phase margin but only 6.23 MHz of bandwidth. We increased the bias currents in both stages by 60% and reduced each feedback resistor from 50 kΩ to 25 kΩ.

Bandwidth rose to **9.77 MHz**, 2.3% below the 10 MHz target. Phase margin fell to **73.7°**, and power rose from 1.62 to **2.58 mW**.

<div style="display:flex; flex-wrap:wrap; gap:1em; margin:1.25em 0;">
  <div style="flex:1 1 300px; min-width:0;">
    <a href="{{ site.baseurl }}/images/projects/ee4312-cmos-driver/ac_final.png"><img src="{{ site.baseurl }}/images/projects/ee4312-cmos-driver/ac_final.png" alt="Cadence AC analysis with the −3 dB point marked at 9.77 MHz" style="display:block; width:100%; height:auto;"></a>
    <p style="margin:0.45em 0 0; text-align:center; font-size:0.85em;"><em>Closed-loop frequency response</em></p>
  </div>
  <div style="flex:1 1 300px; min-width:0;">
    <a href="{{ site.baseurl }}/images/projects/ee4312-cmos-driver/stb_final.png"><img src="{{ site.baseurl }}/images/projects/ee4312-cmos-driver/stb_final.png" alt="Cadence loop gain and phase with a 6.95 MHz crossover and 73.7° phase margin" style="display:block; width:100%; height:auto;"></a>
    <p style="margin:0.45em 0 0; text-align:center; font-size:0.85em;"><em>Loop gain and phase</em></p>
  </div>
</div>

# Step Response

A **+1 mV input step** produced a 2.00 mV change at the output. The output settled to within 1% in **58 ns** with **0.84% overshoot**.

<div style="max-width:620px; margin:1.25em auto;">
  <a href="{{ site.baseurl }}/images/projects/ee4312-cmos-driver/step_p1_final.png"><img src="{{ site.baseurl }}/images/projects/ee4312-cmos-driver/step_p1_final.png" alt="Cadence transient simulation of the +1 mV input step and output waveform with peak and settling markers" style="display:block; width:100%; height:auto;"></a>
</div>
