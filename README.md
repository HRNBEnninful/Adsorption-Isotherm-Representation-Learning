### Learning Transferable Representations of Adsorption Isotherms
--- Code and Reproducibility Package


[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)  
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.5.2-yellow.svg)](https://scikit-learn.org/stable/)  
[![Plotly & Dash](https://img.shields.io/badge/Plotly-Dash-orange.svg)](https://plotly.com/dash/) 
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)  
[![DOI](https://zenodo.org/badge/18178231.svg)](https://doi.org/10.5281/zenodo.18178231)

---

This repository provides the full data ingestion, representation learning, and evaluation pipeline used in the manuscript:

“Learning Transferable Representations of Adsorption Isotherms Across Adsorbates and Temperatures.”

The code operates directly on experimental adsorption isotherms from the NIST Adsorption Isotherm Database (ISODB) and implements leakage-safe benchmarking to evaluate transferable representations across materials, adsorbates, and temperatures.

---

### Overview

The codebase implements the following stages:

1. Raw data ingestion and normalization
. Parse ISODB JSON records
. Normalize pressure and uptake units
. Interpolate isotherms onto a fixed log-spaced pressure grid

2. Self-supervised representation learning
. Train a masked autoencoder (AE) on discretized isotherm curves
. Optional curvature regularization to promote physically smooth reconstructions

3. Qualitative diagnostics (visualization only)
. UMAP projections of learned embeddings
. Colored by adsorbate identity or temperature
(Explicitly transductive and not used for quantitative evaluation)

4. Leakage-safe downstream benchmarking
. Material-level GroupKFold cross-validation
. Linear probes for physically meaningful scalar targets
. Stratified error analysis by adsorbate and temperature

All reported benchmarks are leakage-safe, unless explicitly labeled as diagnostic visualization.

--- 

### 🔬 Core Analyses Implemented

1. ISODB Ingestion

. Functionality
    - Recursively scans an ISODB library directory for JSON files
    - Converts pressure units to pascals (Pa)
    - Preserves relative-pressure isotherms (p/p₀) on a separate grid
    - Converts adsorption uptake to mmol g⁻¹ where possible
    - Interpolates each isotherm onto a fixed log-spaced grid (default: 96 points)
    - Discards isotherms with fewer than 8 valid data points
    - Outputs a flat CSV file suitable for downstream modeling

. Output
isotherms.csv

. Key columns include:
    - material, adsorbate, T
    - pressure_type (absolute or relative)
    - q_0 ... q_95 (interpolated uptake values)

2. Representation Learning and Benchmarking

Script
Adsorption.py

(i) Main components
. Self-supervised autoencoder
    - Input: discretized isotherm curves
    - Random masking of pressure points (default: 25%)
    - Reconstruction loss computed only on masked entries
    - Optional curvature regularization to penalize nonphysical oscillations

. Learned representations
    - Latent dimension: 128
    - Encoder is frozen for downstream evaluation

. Baseline representations
    - Hand-crafted curve descriptors (explicitly excluding target-defining pressure points to avoid leakage)
    - Principal component analysis (PCA) of raw isotherms

3. Downstream Evaluation

(i) Tasks
Three physically meaningful scalar targets are derived directly from the isotherm:
. Low-pressure uptake increment
. High-pressure uptake
. Working capacity

(ii) Evaluation protocol
. GroupKFold cross-validation by material (leakage-safe)
. Linear ridge regression probes
. Targets standardized using training folds only

(iii) Reported metrics
. Mean Absolute Error (MAE)
. Root Mean Squared Error (RMSE)
. Mean ± standard deviation across folds

4. Stratified and Diagnostic Analyses

The pipeline additionally produces:
(i) Error metrics stratified by:
. Adsorbate identity
. Temperature bins

(ii) Combined RMSE + MAE bar plots (Top-5 adsorbates + “Other”)

(iii) Out-of-fold parity plots:
. Pooled
. Per-adsorbate
. Per-temperature-bin

All parity plots are generated strictly from out-of-fold predictions.

---

### 📁 Repository Structure

.
├── Adsorption.py            # Full ingestion, representation learning and benchmarking pipeline
├── artifacts_isodb/           # Generated figures and tables (created at runtime)
├── README.md                  # This file

---

## ⚙️ Requirements
Exact package versions used in the manuscript:
. Numpy==2.3.5
. Scipy==1.17.0
. Pandas==2.3.3
. Scikit-learn==1.8.0
. Torch==2.9.1
. Plotly==6.5.2
. Kaleido==1.2.0
. Umap-learn==0.5.11
. Nbformat==5.10.4

. Isodbtools @ git+https://github.com/NIST-ISODB/isodbtools.git

---

## Runtime Environment

- Python: 3.13.3
- OS: Windows 11 (64-bit)

The code does not rely on Python-version-specific features and is expected to be compatible with Python ≥3.10, subject to library availability.

---

### 🚀 Usage

Run the full analysis
python Adsorption.ipynb

This will:
. Train the self-supervised autoencoder
. Generate all main-text figures
. Generate all supplementary figures and tables
. Save outputs to artifacts_isodb/
. Run all leakage-safe benchmarks and stratified analyses

---

### 🔁 Reproducibility

. All random seeds fixed
. Deterministic inference
. Leakage-safe evaluation throughout
. No hyperparameter tuning on test data
. All preprocessing steps applied consistently across folds

---

## 📜 License

Creative Commons Attribution Share Alike 4.0 International
Permits almost any use subject to providing credit and license notice. Frequently used for media assets and educational materials. The most common license for Open Access scientific publications. Not recommended for software.

---

## 📬 Author

For questions or clarifications related to the methodology or scripts, please contact the corresponding author listed in the manuscript.

- Developed By: Henry Reynolds Nana Benyin Enninful
- 📧 Email: hrnbenninful@gmail.com
- 🐙 GitHub: @HRNBEnninful
- 💼 LinkedIn: https://www.linkedin.com/in/henryrnbenninful/

---
