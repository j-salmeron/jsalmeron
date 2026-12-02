---
layout: page
title: Research
permalink: /research/
nav: true
nav_order: 2
---


My research lies at the intersection of applied mathematics, computational science, and soft matter physics. I am particularly interested in using differential equations and computational modeling to understand how physical mechanisms give rise to complex collective behavior, especially in biological systems, active matter, liquid crystals, and complex fluids. More broadly, my work combines thermodynamics, continuum mechanics, numerical analysis, and scientific computing to develop models that are both physically consistent and computationally tractable.

Across my research projects, a recurring question is how local interactions, material properties, and physical constraints shape the behavior of complex systems. Liquid crystals provide a particularly rich setting for exploring this question: they are states of matter with properties intermediate between those of solids and liquids, and their organization is also relevant to biological systems. For example, liquid crystalline structures have been observed in liver lobules ([Morales-Navarrete et al., 2019](https://doi.org/10.7554/eLife.44860)).

I am also interested in extending these ideas beyond soft matter physics to social and educational settings. In particular, I lead and collaborate on research examining the social dynamics and individual circumstances that shape students' entry into and retention in STEM. I have also supervised undergraduate students working at the intersection of computational fluid dynamics, machine learning, and optimization through [Clubes de Ciencia México](https://clubesdeciencia.mx/).

## Research projects

### 1. Thermodynamics and numerical modeling of multicomponent liquid crystals

My doctoral research focused on the dynamics of active and lyotropic (concentration-dependent) liquid crystals. I developed a thermodynamically consistent, multicomponent model of lyotropic liquid crystals through the out-of-equilibrium GENERIC framework, coupling composition, momentum, orientational order, and energy. I then translated this theory into numerical methods and computational simulations of binary systems, reproducing experimental results under equilibrium conditions and shear and Couette flow, in both two and three dimensions.

The work resulted in the open-source Julia package [LiquidCrystals.jl](https://github.com/depablogroup/LiquidCrystals.jl) and the article [*Out-of-equilibrium modeling of lyotropic liquid crystals: from binary simulations to multi-component theory*](https://doi.org/10.1103/9sq5-sqlg). In the JuliaCon 2025 talk below, we present the numerical methods and showcase the dynamical behavior captured by our simulations.

#### JuliaCon 2025 presentation

*Liquid Crystal Modeling: Thermodynamics & Numerical Methods*


<iframe width="100%" height="450" src="https://www.youtube-nocookie.com/embed/ZuCHbhhp2-4" title="Liquid Crystal Modeling: Thermodynamics and Numerical Methods | JuliaCon 2025" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

[View the talk on YouTube](https://www.youtube.com/watch?v=ZuCHbhhp2-4) · [JuliaCon presentation page](https://pretalx.com/juliacon-2025/talk/CGGQBT/)

### 2. Active lyotropic liquid crystals and hybrid numerical methods

This project extends my work on the thermodynamic modeling of lyotropic liquid crystals to active systems, where internal energy consumption, in this case, biochemical energy converted into mechanical work, drives spontaneous fluid motion and complex collective dynamics. I developed a hybrid numerical method combining two spatial discretization approaches: a Galerkin Lattice–Boltzmann solver and upwind finite differences, to solve the coupled equations governing fluid flow, orientational order, and composition. The method simulates active lyotropic liquid crystals using the thermodynamic theory developed in my PhD thesis, including the order-coupled Navier–Stokes equations. It builds on the active-turbulence results presented in my thesis while offering improved numerical stability.

The simulation is shown below alongside the corresponding experimental video. Note that the simulated concentration range is consistent with the experimental setup (shown on the right).

<div style="display: flex; flex-wrap: wrap; gap: 2%;">
  <div style="width: 49%;">
    <p><strong>Simulation video</strong></p>
    <video controls width="100%">
      <source src="{{ '/assets/video/Media2.mp4' | relative_url }}" type="video/mp4">
    </video>
  </div>
  <div style="width: 49%;">
    <p><strong>Experimental video</strong></p>
    <video controls width="100%">
      <source src="{{ '/assets/video/Media1com.mp4' | relative_url }}" type="video/mp4">
    </video>
  </div>
</div>

(courtesy of Dr. Antonio Tavera)

### 3. Machine learning and optimization for complex-fluid modeling

This project explores the use of artificial intelligence and machine learning to address computational challenges in complex-fluid modeling. I supervised three undergraduate students (Roberto Garcés, Miranda Naranjo, and Angélica Gutiérrez) from Mexican institutions (UNAM, IPN, and UAEMx) through a 10-week research project at Clubes de Ciencia México (CdeCMx), combining computational fluid dynamics, machine learning, and optimization.

We investigated whether machine-learning methods could help solve complex-fluid equations and accelerate computationally expensive traditional solvers. In particular, we used machine-learning techniques and optimization algorithms to model phase behavior dynamically and estimate computational parameters that are often empirically calibrated or measured. The project culminated in a research poster reporting promising findings.

**Optimization**

We developed an optimization approach to estimate the interfacial parameter, which is often determined experimentally, directly from simulation data generated with my own LiquidCrystals.jl code, which solves the Cahn–Hilliard equation. The video below shows the simulation used in this process, while the plot illustrates the parameter estimation (0.5% error compared to the original parameter).

<div style="display: flex; flex-wrap: wrap; gap: 2%;">
  <div style="width: 49%;">
    <p><strong>Optimization simulation video</strong></p>
    <video controls width="100%">
      <source src="{{ '/assets/video/CH.mp4' | relative_url }}" type="video/mp4">
    </video>
  </div>
  <div style="width: 49%;">
    <p><strong>Parameter estimation plot</strong></p>
    <img src="{{ '/assets/video/CHopt.png' | relative_url }}" alt="Parameter estimation plot" style="width: 100%;">
  </div>
</div>

**Machine learning**

We used a DeepONet neural network trained on simulation data generated with my [LiquidCrystals.jl](https://github.com/depablogroup/LiquidCrystals.jl) code to reproduce the dynamical behavior of the system. The comparison below shows the original simulation on the left and the neural network prediction on the right.

<div style="width: 100%;">
  <p><strong>Original simulation and DeepONet prediction comparison</strong></p>
  <img src="{{ '/assets/video/ML.png' | relative_url }}" alt="Original simulation and DeepONet prediction comparison" style="width: 100%;">
</div>

**Code:** GitHub repository forthcoming.

### 4. Liquid crystal dynamics on curved surfaces

This project investigates the evolution of liquid-crystal orientational order on curved, non-Cartesian geometries. Using differential geometry, I derived the Laplace–Beltrami operator for a second-order tensor and implemented a numerical solution for the evolution of the Q-tensor, which describes liquid-crystal ordering, on spherical and cylindrical surfaces.

See video of the simulation below:

**Cylindrical geometry video**

<div style="display: flex; flex-wrap: wrap; gap: 2%;">
  <div style="width: 100%;">
    <p><strong>Cylindrical geometry video</strong></p>
    <video controls width="100%">
      <source src="{{ '/assets/video/4.mp4' | relative_url }}" type="video/mp4">
    </video>
  </div>
</div>

*Manuscript in preparation.*

### 5. Poroelastic dynamics of actomyosin networks

During my master's research in Chemical Biology at the University of Geneva, in collaboration with EPFL, I studied the mechanics of actomyosin networks. These are contractile assemblies of motor proteins and filaments involved in cell motility and mechanical organization.

Here, I Developed and solved the hydrodynamic theory modeling the actomyosin network (a contractile gel of motor proteins and filaments underlying cell motility) as a poroelastic material. Results reproduce observed behavior: contraction starts at the edges, fluid flows, and the sheet folds.

This work was published in [*Nature Communications*](https://doi.org/10.1038/s41467-018-04829-x).

### 6. STEM education and social dynamics

Together with collaborators, I investigate the social dynamics shaping students' entry into and retention in STEM. This interdisciplinary project connects questions of identity, social environments, and academic trajectories with quantitative research.

The study is based on a binational survey of approximately 650 undergraduate students at UNAM and the University of Chicago, investigating how personal identity, including sexuality, family and peer relationships, cultural environments, and financial circumstances, influence students' experiences and decisions in STEM.

Further information is available on the [STEM Profile project website](https://voices.uchicago.edu/stem-profile).

*Manuscript in preparation.*
