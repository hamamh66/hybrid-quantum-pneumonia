# Hybrid Quantum–Classical AI for Pneumonia Risk Prediction

This repository contains the code and experimental toolkit associated with the research project:

> **Hybrid Quantum–Multimodal Prognostic Modeling for Pneumonia Risk Prediction**  
> (submitted to *Current Research in Translational Medicine*)

## Overview
We propose a **hybrid quantum–classical machine learning framework** for pneumonia-related risk prediction using multimodal clinical data.  
The project emphasizes:
- Rigorous evaluation (ROC, PR, calibration, DCA)
- Clinically interpretable metrics
- Reproducibility and transparency

## Contents
- `notebooks/` – Main experimental notebook (evaluation pipeline)  
- `src/` – Modular code (preprocessing, models, training, evaluation)  
- `data/` – Instructions for obtaining public datasets (no patient data shared)  
- `figures/` – Example output plots  
- `results/` – Example result tables  

## Requirements
Python ≥ 3.9  
Main libraries:
- PyTorch  
- scikit-learn  
- NumPy, pandas, matplotlib  
- PennyLane / Qiskit  

Install dependencies:
```bash
pip install -r requirements.txt
```

## Running the experiments
Open the notebook:
```bash
jupyter notebook notebooks/Experimental_Setup_Evaluation_Toolkit_v6.ipynb
```

Run all cells to reproduce:
- ROC and PR curves  
- Calibration analysis  
- Decision Curve Analysis  
- Performance tables  

The notebook also supports execution in **Google Colab** with automatic Google Drive export.

## Data availability
No patient-level data are included.  
Instructions for accessing the public datasets used in the study are provided in `data/README.md`.

## Reproducibility
All experiments use fixed random seeds and predefined train/validation/test splits to ensure reproducibility.

## License
This project is released under the MIT License.

## Contact
Habib Hamam  
Université de Moncton  
Email: (add your email here)
