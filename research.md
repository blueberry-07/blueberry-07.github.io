---
layout: default
title: Research
permalink: /research/
---

# Research and projects

Here I will put some info about the research projects I have worked on.

## Publications

[1] &nbsp; **Terry C. W. Lam**, Niamh O’Neill, Christoph Schran, Lars L. Schaaf; Noise-resilient training of machine learning interatomic potentials. J. Chem. Phys. Oct 2026; 165 (14): 144116. [https://doi.org/10.1063/5.0327092](https://doi.org/10.1063/5.0327092)

## Current Projects
### Geometry-induced transition in information-optimal mixing at low Reynolds number

<span style="color:#77736c">Oct 2026 - ongoing</span>

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/research/AdvecDiffusion.png' | relative_url }}"
    alt="Diffusion and advection"
    style="max-width: 40%; width: 500px;"
  >
</figure>

This is my ongoing masters project at the <a href="https://www.tcm.phy.cam.ac.uk/~as3546/">Souslov Lab</a> at Cambridge with Anton Souslov and Luca Cocconi.  Using mutual information as an assumption-free metric for mixing, we study what is the optimal shear profile in a Taylor-Couette cell to mix fluids at the low Reynolds number limit.  In particular, we will try to characterise a 'transition' in the optimal profile from a single-pulse profile to a two-pulse profile and the role of geometry in this, using numerical PDE simulations and analytical methods. 


### Dielectric response of Li-ion battery electrolytes

<span style="color:#77736c">Jun 2026 - ongoing</span>

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/research/MD_sim.gif' | relative_url }}"
    alt="Electrolyte MD simulation"
    style="max-width: 40%; width: 500px;"
  >
</figure>

This is a summer project I did at the <a href="https://fonglab.caltech.edu/">Fong Lab</a> at Caltech with Kara Fong and Nidhish Lella, which I am still continuing.  This project is about studying the dielectric spectrum \\( \varepsilon (f) \\) of battery electrolytes, which can be used to deduce the dielectric constant \\( \varepsilon_r \\) of an electrolyte, a parameter that determines the strength of all electrostatic interactions and therefore important in battery design.  However, the dependence of dielectric properties with Li-salt concentration in organic solvents is non-monotonic, and the reason behind is not well understood.  The project uses molecular dynamics (MD) simulations to elucidate the physical mechanisms behind, since we can decompose the dielectric spectrum into contributions from different interactions among ions and solvents.


## Past Projects
### Noise-resilient training of Machine Learning Interatomic Potentials

<span style="color:#77736c">Jul 2025 - Oct 2026</span>

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/research/MLIP_schematic.png' | relative_url }}"
    alt="MLIP training schematic"
    style="max-width: 40%; width: 500px;"
  >
</figure> 

This is a summer project I did at the <a href="https://www.fast-group.phy.cam.ac.uk/">FAST group</a> at Cambridge with Christoph Schran and Lars Schaaf.  Machine learning interatomic potentials (MLIPs) are often trained on vast datasets of reference data, but bad calculations can add difficult-to-identify noise, degrading the performance of the MLIP.  The project introduces a noise-resilient training method that automatically down-weights noisy samples, without requiring manual filtering. We show that this method can prevent overfitting, and improve the accuracy of energy-force prediction. 

Read about the results on the Journal of Chemical Physics: [paper](https://pubs.aip.org/aip/jcp/article/165/14/144116/3406405/Noise-resilient-training-of-machine-learning)


### Part II coursework

<span style="color:#77736c">Jan 2026 - May 2026</span>

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/research/DDMfig.png' | relative_url }}"
    alt="DDM figure"
    style="max-width: 40%; width: 500px;"
  >
</figure>

I did two projects as part of the Part II assessment.  I first did a 2-week experimental project on the dynamics of complex fluids, using optical methods such as dynamic light scattering (DLS) and differential dynamic microscopy (DDM).  From this, we can study Brownian motion (governed by the Einstein-Stokes equation) as well as non-Brownian motion, where we performed microrheological measurements on polymer solutions. [report](/assets/files/DCF_report.pdf)

I also did a research review project, which is on the Boltzmann equation and how it can be used to study collective modes in hot collisionless plasmas and Fermi liquids. [report](/assets/files/Research_review.pdf)

### Cosmic Microwave Background (CMB) gravitational lensing power spectrum reconstruction using a modified four-point Internal Linear Combination (ILC) method

<span style="color:#77736c">Jul 2024 - Oct 2024</span>

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/research/ILC_schematic.png' | relative_url }}"
    alt="ILC-CMB schematic"
    style="max-width: 40%; width: 500px;"
  >
</figure>

This is a summer project I did with Jack Kwok and William Coulton at the Kavli Institute of Cosmology at Cambridge.  The project studies how gravitational lensing distorts the paths of photons of the CMB, and hence is reflected in the temperature anisotropies of the CMB observed today.  However, there are many other sources of anisotropies, which is why the ILC method is employed to obtain an estimator of the effect of gravitational lensing.  We come up with a way of estimating the gravitational lensing power spectrum, which is a 4-point correlation function of the temperature anisotropy due to lensing. [writeup](/assets/files/ILC_report.pdf)