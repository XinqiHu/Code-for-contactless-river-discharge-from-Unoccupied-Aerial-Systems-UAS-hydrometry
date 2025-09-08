# Code for Contactless River Discharge from Unoccupied Aerial Systems (UAS) Hydrometry

[![DOI](https://zenodo.org/badge/1048409724.svg)](https://doi.org/10.5281/zenodo.17076865)
![License: BSD-3-Clause](https://img.shields.io/badge/License-BSD%203--Clause-blue.svg)

---

##  Version
**v1.0.0** – Initial release

---

## Authors
- **Xinqi Hu**  
  Contact: [xinqi.hu@tum.de](mailto:xinqi.hu@tum.de)  
  ORCID: [0000-0001-9648-2099](https://orcid.org/0000-0001-9648-2099)  

- **Zhen Zhou**

---

## Description
This script is part of the **UAWOS project** (Unmanned Airborne Water Observing System, Grant Agreement No: 101081783).  

It is designed to calculate river cross-sectional discharge based on pre-processed hydrometric variables derived from drone-borne measurements.  

The required inputs include:  
- Surface flow velocity (Doppler Radar)  
- Bathymetry (WPR)  
- Water surface elevation (Radar altimetry)  
- DEM data  

The script integrates these variables along defined cross-sections to estimate discharge.

---

## Keywords
- UAS hydrometry  
- Contactless discharge  

---

## Repository contents
- **UAWOS_Discharge_processing_example.py** – Example script for discharge processing  
- **UAWOS_Discharge.py** – Core script with the main class implementation for discharge calculation  
- **UAWOS_Utilities.py** – Supporting utility functions for class operations  
- **uawos.yaml** – Environment configuration file  
- **Introduction.docx** – Documentation introducing the code and its usage  
- **readme.txt** – General instructions and information for running the code  

---

## Inputs
UAWOS dataset:  
- **Level 3 products**: surface velocity, river bathymetry, water surface elevation  
- **Level 4 product**: full geometry  

---

## Outputs
- `*_result.csv`  
  → Cross-section properties, discharge (Q), and Manning–Strickler coefficients (Ks) for the deterministic (non-ensemble) run.  

- `*_ensemble.csv`  
  → Ensemble statistics (mean and standard deviation) of discharge and Manning–Strickler coefficients across Monte Carlo samples.  

- `*_uncertainty_contribution.csv`  
  → Relative contribution of each input variable (e.g., bathymetry, velocity, WSE, WSS) to the total output uncertainty.  

- `*-geometry.png`  
  → Plot of the cross-section geometry used in the discharge calculation.  

- `*-report.html`  
  → HTML-formatted summary report including input parameters, computed results, and uncertainty analysis.  

---

## License
This project is licensed under the **BSD 3-Clause License** – see the [LICENSE](LICENSE) file for details.  

---

## Environment
- Developed and tested in: **Spyder 5.5.1 (Anaconda, Python 3.12)**  
- Uses `# %%` code cell markers for interactive execution (compatible with Spyder, VSCode, and JupyterLab).  

---

## Dependencies
Python environment specified in `uawos.yaml`.  

To create the environment:
```bash
conda env create -f uawos.yaml
conda activate UAWOS
