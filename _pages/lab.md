---
layout: page
permalink: /lab/
title: lab
description: Computational Electromagnetics Laboratory
nav: true
nav_order: 6
---

### About the Lab

The Computational Electromagnetics Laboratory (CEM Lab) is my research lab in the Department of Electronic Engineering at National Taipei University of Technology. The lab develops numerical methods for electromagnetic problems, turns them into open-source software, and applies them to antennas, scattering, and optics.

### Research Areas

- **Computational electromagnetics:** full-wave methods such as FDTD, PSTD, MoM, and FEM, with work on source implementation, near-to-far-field transformation, and error diagnostics for these simulations.
- **High-frequency asymptotic techniques:** the uniform theory of diffraction (UTD) and its numerical implementation.
- **Antenna measurement theory:** near-to-far-field transformation, radiation pattern reconstruction from reduced sampling, and phased array calibration.
- **Differentiable simulation and inverse design:** gradient-based design of metasurfaces and multilayer electromagnetic shields with differentiable method-of-moments and transfer-matrix solvers.
- **Light scattering and propagation in random media:** numerical studies of focusing light through scattering media and optical phase conjugation.

The papers behind each area are on the [publications](/publications/) page.

### Software

I release research code as open-source software, mainly in Julia. Packages include DiffMoM.jl for method-of-moments simulation and inverse design, UTDKernels.jl for wedge diffraction, and RadiationPatterns.jl for visualizing radiation patterns. The full list is on the [repositories](/repositories/) page.

### Prospective Students

Students interested in (1) numerical simulations, (2) software development, (3) antenna measurement theory, or (4) computational electromagnetics are welcome to contact me via [email](mailto:{{ site.data.socials.email | encode_email }}).

Slides and notes from my graduate courses on electromagnetic theory, the geometrical theory of diffraction, the Fourier transform, and mathematical physics are on the [courses](/courses/) page.
