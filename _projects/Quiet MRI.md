---
title: Quiet MRI
description: |
  <span style="text-align: justify; display: block;">
    Our research develops upon standard ZTE to enable (i) quiet T1-weighted imaging and (ii) quiet, dynamic imaging with flexible temporal resolution.
  </span>
people:
  - Shreya Ramachandran
  - Michael (Miki) Lustig
layout: project
category: Advanced Acquisition Methods
images:
  - "/images/gallery/arc_zte_dce.gif"
  - "/images/research/QuietMRI_1.png"
  - "/images/research/QuietMRI_2.png"
last-updated: 2026-11-10
---

<p style="text-align: justify;">
Loud acoustic noise is well-acknowledged as one of the main reasons for patient discomfort in MRI, especially for pediatric patients. For unsedated neonates scanned with the feed-and-swaddle technique, the loud acoustic noise can often wake them up and lead to an unsuccessful exam. Zero echo time (ZTE) imaging (based on RUFIS) enables the unique combination of low acoustic noise and high sampling efficiency, where >99% of each TR can be used for sampling. Our research develops upon standard ZTE to enable (i) quiet T1-weighted imaging and (ii) quiet, dynamic imaging with flexible temporal resolution. We jointly design the quiet acquisition along with an inverse problem-based reconstruction to enable novel applications of quiet MRI in clinical settings.
</p>

<p style="text-align: justify;">
Our latest work, <b>Arc-ZTE</b>, continuously slews the ZTE readout gradients to trace arcs in k-space that are sequentially rotated to form an incoherent trajectory. The rotation angles are optimized to promote temporal k-space coverage while penalizing gradient refocusing. Compared with radial ZTE, Arc-ZTE provides stable k-space coverage and improved sampling incoherence while remaining 20–35 dB quieter than conventional 3D sequences. Combined with a subspace-constrained reconstruction, it enables near-silent, free-breathing dynamic imaging, resolving respiratory motion at 0.5 s/frame and contrast uptake in near-silent DCE-MRI at 1.1 s/frame.
</p>


## Key Contributions

- **Quiet T1-weighted Imaging**: Developed novel acquisition and reconstruction methods to enable T1-weighted imaging with minimal acoustic noise using Zero Echo Time (ZTE) sequences
- **Quiet Dynamic Imaging**: Extended quiet MRI capabilities to dynamic imaging with flexible temporal resolution, maintaining low acoustic noise throughout the acquisition
- **Arc-ZTE**: Continuously-slewed Zero-TE imaging with incoherent temporal sampling, enabling flexible retrospective choice of temporal resolution for near-silent dynamic MRI (Magnetic Resonance in Medicine, 2026)
- **Near-Silent DCE-MRI**: Demonstrated near-silent, free-breathing dynamic contrast enhanced imaging, visualizing rapid contrast uptake at 1.1 s/frame
- **Joint Acquisition-Reconstruction Design**: Co-designed quiet acquisition parameters with inverse problem-based reconstruction algorithms to optimize image quality while minimizing noise
