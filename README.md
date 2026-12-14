# CoreMap: CTP Core Topography and Futile Recanalization Prediction

Official research implementation and web-based prototype for "Computed Tomography Perfusion Core Topography and Futile Recanalization After Thrombectomy: Hemisphere-Specific Associations and Prediction".

- Live Web Application: https://yaozl-coremap-research.streamlit.app/

## Overview

CoreMap is an automated, CPU-only framework that repurposes routinely generated CT perfusion (CTP) ischemic core masks into hemisphere-specific, multi-atlas topographic features and individualized 90-day futile recanalization (mRS 3–6 despite successful reperfusion) risk estimates after endovascular thrombectomy (EVT).

## Processing Pipeline

1. Spatial Normalization (`research_processing.py`, `registration.py`):
   - Native 3D NIfTI CBF images, binary ischemic core masks, and the MNI152 1-mm brain reference are reoriented to RPI orientation.
   - CBF-to-MNI152 registration is performed using ANTsPy (`Rigid` initialization followed by `SyN` nonlinear registration) on a single ITK thread with a fixed seed (`20260921`).
   - Estimated transforms are applied to the ischemic core mask using label-preserving interpolation (`genericLabel`) and to the CBF map using linear interpolation for alignment QC visualization.
2. Multi-Atlas Regional Quantification (`predictor.py`):
   - Registered MNI-space core masks are overlaid onto three 1-mm standard atlases: AAL3, JHU ICBM-DTI-81, and Brainnetome (BN246).
   - Based on the DSA-defined culprit lesion hemisphere (`Left` or `Right`), regional core burdens are extracted for the five fixed ipsilateral ROI features per side.
3. Frozen Prediction Models (`model.py`, `dist/models.json`):
   - Applies frozen hemisphere-specific M2 Ridge logistic regression models (Base vs. ROI-augmented; no retraining or feature reselection occurs in the app).
   - The Base model includes age, sex, baseline NIHSS score, and total ischemic core volume in MNI space; the ROI-augmented model additionally includes the five fixed ipsilateral ROI features.
   - Left-sided ROIs: `BN_159` (Volume), `BN_57` (Binary), `JHU_18` (Binary), `JHU_26` (Binary), `JHU_34` (Binary).
   - Right-sided ROIs: `AAL_14` (Volume), `AAL_78` (Proportion), `BN_158` (Volume), `BN_62` (Binary), `JHU_33` (Proportion).

## Run Locally

Requires Python 3.11:

```bash
pip install -r requirements.txt
streamlit run coremap_original.py
```
