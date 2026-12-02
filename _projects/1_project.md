---
layout: page
title: Deep Learning for Whole-Brain 3D Light-Sheet Microscopy
description: With Prof. Maged Goubran, Sunnybrook Research Institute. Neuronal soma segmentation in teravoxel-scale rodent brain images; funded by the 2023 T-CAIREM AI in Medicine Summer Research Studentship.
img: assets/img/raw.gif
importance: 1
category: past
---

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/final_product.gif" title="Raw Image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

Mapping neuronal cell bodies is important to study how the brain functions, understand the mechanisms underlying neurodiseases, and also develop targeted interventions for neurodegenerative diseases. Mouse, often used as an important model organism, have 8–14 million neurons that are in the scale of micrometres, how can people study them?

Thanks to recent advances in tissue clearing technology and light sheet fluorescence microscopy (LSFM) imaging techniques, we can obtain a transparent whole brain image of neuronal cell bodies in mice. Below is an example of the data that I have worked with.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/raw.gif" title="Raw Image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    2D slice image patch of a whole brain 3D light-sheet fluorescence microscopy image after tissue clearing on a healthy mouse. C-Fos immunostaining was used as a marker for neuronal cell bodies.
</div>

As current computational pipelines for identifying the neurons are either 2D-based, or have problems such as low speed, lack of generalizability, and requirement of lots of human intervention.
In this project, I have been working on developing an automatic 3D deep learning-based computational pipeline to segment neuron cell bodies in whole-brain LSFM image data.

The model I am working on is based on U-Net with some modifications that we specifically designed for dealing with 3D LSFM image data. Here are some preliminary results. Below I overlay the model prediction (in blue) and the ground-truth (in red). Note that the branches, colored in red are actually axons not neuron somas, which are mislabeled in groundtruth, whereas our model successfully avoids them. 

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/comparison.gif" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Preliminary results. Visualized using Napari.
</div>


**Publications from this collaboration**

- A. Attarpour, ..., **F. Yu**, ..., M. Goubran. A deep learning pipeline for three-dimensional brain-wide mapping of local neuronal ensembles in teravoxel light-sheet microscopy. [*Nature Methods* 22(3): 600–611, 2025](https://doi.org/10.1038/s41592-024-02583-1).
- T. Xu, ..., **F. Yu**, ..., M. Goubran. Harnessing SSL for Segmentation in 3D Microscopy with Noisy Labels and Hard Patches. [*ECCV 2026*](https://doi.org/10.1007/978-3-032-37435-6_16).
- A. Attarpour, ..., **F. Yu**, ..., M. Goubran. Quantitative profiling of whole-brain connectomes at single-axon resolution using deep learning and high-resolution light sheet microscopy. [*bioRxiv*, 2025](https://doi.org/10.1101/2025.11.14.688340).
