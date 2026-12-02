---
layout: page
title: An Active-Matter Foundation Model for Microtubule–Motor Dynamics
description: Ph.D. research with Prof. Matt Thomson, Caltech. Learning the dynamics and phase transitions of reconstituted active matter from large-scale experiments.
img: assets/img/active_matter.png
importance: 0
category: current
---

Active matter is a class of nonequilibrium systems whose components consume energy locally and self-organize into collective dynamics: contracting networks, condensates, rotating flows, and active turbulence. In microtubule–motor systems, many of the microscopic kinetic parameters that set these behaviors can't be measured directly. My Ph.D. research asks whether a learned model can capture these dynamics from data and reveal the principles that organize them.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/active_matter.png" title="Overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    (A) Motor proteins are expressed from DNA in cell-free (TXTL) droplets and imaged by fluorescence microscopy. (B) The resulting phases include filament formation, extensile, contractile, condensation, static, and rotation. (C) The model encodes recent frames, then predicts pixels directly or predicts local displacements, supervised by velocity fields and speed distributions.
</div>

**What I'm doing**

- **An active-matter foundation model.** I train on the lab's large-scale ActiveDrops data across kinesin motors and motor combinations. The model generalizes across stationary and non-stationary regimes (contraction, condensation, rotation, extensile flows) and to held-out motor concentrations and mixtures.
- **Velocity-space supervision.** Inspired by kinetic theory, the model predicts local displacements and aligns the predicted speed distribution with the observed one, instead of forecasting pixels alone. This cuts cumulative pixel MSE by 20% and speed-distribution KL divergence by 50% over the strongest baselines across 20-step rollouts.
- **A data-driven phase map.** The model's latent embeddings organize by dynamical phase and track time- and concentration-dependent phase transitions, even though neither is an explicit input. This lets us classify phases and detect phase switches.
- **Experiments.** I run in vitro microtubule reconstitution experiments, including fluorescent tubulin labeling and TXTL droplet assays, image the resulting phenotypes, and quantify their flows with optical flow.

This work was accepted as a poster at three NeurIPS 2026 workshops (Sim2Science, Foundation Models for Temporal Systems, and AI for Stochastic Dynamics). See the [publications](/publications/) page.
