---
layout: page
title: Research
permalink: /research/
description: Research projects, scientific contributions, and computational work.
nav: true
nav_order: 3
---

# Research

My research combines applied mathematics, computational science, and soft matter physics. I am particularly interested in using differential equations to model complex systems and understand how different physical mechanisms shape their behavior, with a special focus on biological systems, active matter, liquid crystals, and complex fluids.

I develop theoretical and computational models to investigate the dynamics of systems driven by interactions between composition, orientational order, fluid flow, and energy. My work draws on thermodynamics, continuum mechanics, numerical analysis, and scientific computing to formulate models that are both physically consistent and computationally tractable.

A central theme of my research is understanding how microscopic interactions and physical mechanisms give rise to complex collective behavior. This includes the dynamics of active and multicomponent liquid crystals, the role of hydrodynamic interactions in biological materials, and the mathematical structures underlying these systems. I am also interested in extending these approaches to other fields, including the study of social dynamics and the factors shaping students' trajectories in STEM.

Liquid crystals are fascinating states of matter with properties intermediate between those of solids and liquids, and are particularly relevant to biological systems. For example, liquid crystalline organization has been observed in structures such as liver lobules ([Morales-Navarrete et al., 2019](https://doi.org/10.7554/eLife.44860)).

## Research projects

### 1. Thermodynamics and numerical modeling of multicomponent liquid crystals

My doctoral research focused on the dynamics of active and multicomponent liquid crystals. I developed a thermodynamically consistent model of lyotropic liquid crystals, coupling composition, momentum, orientational order, and energy through the GENERIC framework. I then translated this theory into numerical methods and computational simulations.

**Contribution:** Derived theory, built solver and performed simulations. We present a thermodynamically consistent model of lyotropic (concentration-dependent) liquid crystals, coupling composition, momentum, orientational order and energy. Results match experiments on defect cores in chromonic liquid crystals (water-soluble type) and on droplet shape transitions under shear and parabolic flow.

The work resulted in the open-source Julia package [LiquidCrystals.jl](https://github.com/depablogroup/LiquidCrystals.jl) and the article [*Out-of-equilibrium modeling of lyotropic liquid crystals: from binary simulations to multi-component theory*](https://doi.org/10.1103/9sq5-sqlg).

#### JuliaCon 2025 presentation

*Liquid Crystal Modeling: Thermodynamics & Numerical Methods*

Presented with Pablo Zubieta-Rico and Suraj Sudhakar at JuliaCon 2025.

<iframe width="100%" height="450" src="https://www.youtube-nocookie.com/embed/ZuCHbhhp2-4" title="Liquid Crystal Modeling: Thermodynamics and Numerical Methods | JuliaCon 2025" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

[View the talk on YouTube](https://www.youtube.com/watch?v=ZuCHbhhp2-4) · [JuliaCon presentation page](https://pretalx.com/juliacon-2025/talk/CGGQBT/)

### 2. Active lyotropic liquid crystals and hybrid numerical methods

This project extends my work on the thermodynamic modeling of lyotropic liquid crystals to active systems, where internal energy consumption can drive spontaneous fluid motion and complex collective dynamics. I develop numerical methods to solve the coupled equations governing fluid flow and orientational order.

**Contribution:** Developed a hybrid numerical method, combining a Galerkin Lattice–Boltzmann solver with upwind finite differences, to simulate active lyotropic liquid crystals using my published theory, including the order-coupled Navier–Stokes equations. It extends the active-turbulence results of my PhD thesis (chaotic flow driven by internal biochemical energy consumption) with improved stability.

*Manuscript in preparation.*

### 3. Liquid crystal dynamics on curved surfaces

This project investigates the evolution of liquid-crystal orientational order on non-Cartesian geometries. I use differential geometry to formulate the governing equations on curved surfaces, with applications to spherical and cylindrical geometries.

**Contribution:** Used a differential-geometry approach to derive the Laplace–Beltrami operator for a second-order tensor and solve numerically the evolution of the Q-tensor, which describes liquid crystal ordering, on non-Cartesian geometries (spherical and cylindrical surfaces).

*Manuscript in preparation.*

### 4. Poroelastic dynamics of actomyosin networks

During my master's research in Chemical Biology at the University of Geneva, in collaboration with EPFL, I studied the mechanics of actomyosin networks. These are contractile assemblies of motor proteins and filaments involved in cell motility and mechanical organization.

**Contribution:** Developed and solved the hydrodynamic theory modeling the actomyosin network (a contractile gel of motor proteins and filaments underlying cell motility) as a poroelastic material. Results reproduce observed behavior: contraction starts at the edges, fluid flows, and the sheet folds.

This work was published in [*Nature Communications*](https://doi.org/10.1038/s41467-018-04829-x).

### 5. STEM education and social dynamics

Together with collaborators, I investigate the social dynamics shaping students' entry into and retention in STEM. This interdisciplinary project connects questions of identity, social environments, and academic trajectories with quantitative research.

The study is based on a binational survey of approximately 650 undergraduate students at UNAM and the University of Chicago, investigating how personal identity, including sexuality, family and peer relationships, cultural environments, and financial circumstances, influence students' experiences and decisions in STEM.

Further information is available on the [STEM Profile project website](https://voices.uchicago.edu/stem-profile).

*Manuscript in preparation.*
