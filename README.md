# Storm Alex (2 October 2020): were the "safe" zones of Saint-Martin-Vésubie really safe?

**Author:** Gvantsa Tsikaridze — M1 Environmental Hazards and Risks Management, Université Côte d'Azur

**Course:** GIS Programming — Final project (December 2026)
link to collab:
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GvantsaTsikaridze/M1risks_Gvantsa_Alex_Storm2020/blob/main/Project_Alex_Storm_Gvantsa.ipynb)
## Research question

**Were the "safe" zones of Saint-Martin-Vésubie really safe during Storm Alex?**

To answer it, I measured how much of the area changed by the storm lies outside the red and blue zones of the official flood-risk prevention plan (PPRi, *Plan de Prévention du Risque inondation*, approved 28 May 2010).

## Data

| Data | Source | Use |
|---|---|---|
| Sentinel-1 GRD (IW, VV and VH), ascending track 88 | Copernicus, via Google Earth Engine | Main data: radar change detection |
| Sentinel-2 Surface Reflectance (NDVI) | Copernicus, via Google Earth Engine | Independent check: vegetation loss |
| PPRi flood-risk zones (L_PPRI_006) | data.gouv.fr | Official flood-risk zones (R, B, NR) |
| IGN "Remonter le temps" aerial photos | IGN | Visual validation points |

## Method

1. Study area (mask): PPRi zones + 200 m margin.
2. Sentinel-1 median composites: 18 images before (Aug–Sep 2020), 10 after (3–31 Oct 2020), same track.
3. Change detection: after − before (dB), 20 m median filter, change > 3 dB in VV or VH (checked with histograms: ±2σ ≈ ±2.6 dB).
4. Sentinel-2 NDVI change, threshold chosen with Otsu's method (−0.38).
5. Strict (both satellites) and broad (at least one) affected areas, counted per PPRi zone.
6. Validation with 20 random points on IGN aerial photos.
7. Sensitivity test: 10 combinations of thresholds and margins.

## Main result

- Strict: 24.5 ha affected, 43.1 % outside the red and blue zones (NR + outside PPRi).
- Broad: 111.8 ha affected, 40.4 % outside the red and blue zones.
- Sensitivity test: 35 % to 59 % in all 10 tests.
- Validation: 14 of 20 points (70 %) agree; all 10 detected changes were confirmed, 6 changes were missed, so the affected areas are a minimum.

**Answer: the "safe" zones were not fully safe.**

## Limits

- The radar sees the traces of the flood, not the water itself.
- Flood erosion, landslides and repair works cannot be separated.
- Only one viewing angle (one track); steep slopes can create radar errors.
- NDVI does not see roads or buildings.
- Damage upstream, outside the study area, is not counted: the result is a minimum.
- Copernicus EMSR467 does not cover Saint-Martin-Vésubie.

## How to run

Open the notebook in Google Colab and run all cells. A Google Earth Engine account and project are needed (`ee.Initialize(project=...)`).

## Use of AI

AI (Claude) was used to help create the code and to translate documents from French. All results were checked against my own data. Details are given in the "Use of AI" section of the notebook.
