# Doctoral Portfolio: The Digital Stomach

**Author:** Savindi N. A. Wijenayaka  
**Institution:** Auckland Bioengineering Institute, University of Auckland  
**Thesis Title:** The Digital Stomach: A Computational Roadmap for Gastric Microstructural Discovery

## 📖 Overview
This portfolio serves as the central index for the computational ecosystem developed during my PhD. The work establishes a novel, end-to-end pipeline for the volumetric reconstruction and quantitative analysis of gastric anatomy using high-resolution micro-computed tomography (μCT).

Each section below links to the dedicated repository for that specific stage of the pipeline.

## 📂 Research Modules

### 1. Image Acquisition & Preprocessing
*Optimised protocols for contrast-enhanced μCT
* **Scope:** Refinement of phosphotungstic acid (PTA) and iodine staining protocols, artefact removal, and raw volumetric data handling.
* **Paper:** [Detailed microCT imaging protocol for ex vivo rat stomachs with comparative analysis](https://www.nature.com/articles/s41598-025-18687-3)

### 2. Semantic Segmentation (Deep Learning)
*Automated tissue masking using Attention-Gated Networks.*
* **Scope:** Implementation of multi-scale fusion networks to segment mucosa-submucosa and muscle-serosal layers from intact rat stomachs.
* **Key Tech:** PyTorch, Computer Vision.

### 3. Microstructural Quantification
*The core analysis engine for geometric and structural characterisation.*
* **[Laplace 3D Thickness Analysis:](https://github.com/savindi-wijenayaka/PyLaplace3D)** Python-based implementation for computing precise wall thickness maps.
* **[3D Fibre Orientation Analysis:](https://github.com/savindi-wijenayaka/fiber-tracking)** MATLAB-based Structure Tensor analysis to quantify fibre angles and fractional anisotropy.

### 4. Statistical Shape Modelling
*Population-level anatomical variability.*
* **Scope:** Particle-based shape modelling to capture and visualise inter-sample gastric variations.

## 💻 Technical Note: System Requirements

The computational demands vary significantly between the different analysis modules.

* **Laplace Thickness Pipeline:**
    * **30 μm Resolution:** Feasible on a standard workstation of 32 GB RAM.
    * **7.5 μm Resolution:** Requires a High-Performance Computing (HPC).

* **Fibre Orientation Pipeline (MATLAB):**
    * **30 μm Resolution:** Requires HPC. The memory overhead for structure tensor generation generally exceeds standard workstation capacities.

<!--
## 📄 Publications & Thesis
* **PhD Thesis:** [Link / DOI]
* **Paper 1:** [Title & Link]
* **Paper 2:** [Title & Link]
-->
---
*For inquiries regarding specific methodologies, please refer to the documentation within the individual repositories.*
