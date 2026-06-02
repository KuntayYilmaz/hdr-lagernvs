# HDR-LagerNVS

Feed-forward **High Dynamic Range Novel View Synthesis (HDR-NVS)** from **multi-exposure, multi-view LDR images** using a pretrained **LagerNVS** backbone.

**Project:** Feed-Forward HDR Novel View Synthesis with a LagerNVS Backbone

**Authors:** Kuntay Yilmaz, Yigit Kaya Bagci

**Institution:** Hacettepe University

**Course:** Computational Photography

**Paper:** [View Final Report](https://kuntayyilmaz.github.io/hdr-lagernvs/hdr_lagernvs_final_paper.pdf)

---

## Repository Status

This repository is currently being organized for public release.

* [x] Final project report
* [x] Project summary and main findings
* [ ] Code cleanup and release
* [ ] Experiment scripts
* [ ] Configuration files
* [ ] Evaluation instructions
* [ ] Example outputs / qualitative results

**TODO:** The implementation code, experiment scripts, and reproducibility instructions will be released after cleanup.

---

## Overview

HDR novel view synthesis aims to synthesize novel HDR views, or exposure-controlled LDR views, from multi-view LDR images captured at different exposure levels. Most strong HDR-NVS methods, such as HDR-NeRF and recent HDR Gaussian Splatting variants, rely on per-scene optimization. This project investigates a different operating point:

> Can a strong pretrained feed-forward LDR NVS model be repurposed for HDR-NVS without full per-scene optimization?

We use **LagerNVS** as a frozen feed-forward LDR NVS backbone and study how it behaves under HDR-NVS exposure variation. The project evaluates several training-free and lightweight adaptation strategies, including:

* consistent-exposure LagerNVS diagnostics,
* mixed-exposure and exposure-normalized inputs,
* NVS-first HDR merging,
* Robust PU21 / PQ encoded-HDR transport,
* source-only fitted tone mappers for rendered LDR-OE / LDR-NE evaluation,
* lightweight LateAdapter diagnostics.

---

## Main Findings

Our experiments show that naive mixed-exposure inputs strongly degrade the frozen LDR backbone. Rendering exposure-consistent brackets separately and merging them after NVS gives the strongest training-free HDR PSNR/SSIM among our baselines, while Robust PU21 improves perceptual LPIPS.

Compared with GaussHDR, our feed-forward baselines produce a first HDR prediction in seconds rather than tens of minutes, but GaussHDR remains substantially stronger in reconstruction quality and post-optimization rendering speed.

Overall, LagerNVS is a useful fast baseline and diagnostic backbone for HDR-NVS, but competitive feed-forward HDR-NVS likely requires HDR-aware training, stronger radiometric supervision, or hybrid feed-forward plus refinement methods.

---

## Acknowledgements

This project was completed for the Computational Photography course at Hacettepe University. It builds on LagerNVS, HDR-NeRF, GaussHDR, InstantHDR, X2HDR, and related HDR-NVS / feed-forward NVS research.
