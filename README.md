# Storm Alex (2 October 2020): were the "safe" zones of Saint-Martin-Vésubie really safe?
**Author:** Gvantsa Tsikaridze — M1 Environmental Hazards and Risks Management, Université Côte d'Azur
**Course:** GIS Programming — Final project (December 2026)

## Research question

How much of the area changed by Storm Alex was outside the red and blue zones of the official flood-risk map (PPRi, approved 28 May 2010) of Saint-Martin-Vésubie?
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
6. Sensitivity test: 10 combinations of thresholds and margins.

## Main result

- Strict: 24.5 ha affected, 43.1 % in zones considered safe (NR + outside PPRi).
- Broad: 111.8 ha affected, 40.4 % in zones considered safe.
- Sensitivity test: 35 % to 59 % in all 10 tests.

- ## Limits

- The radar sees the traces of the flood, not the water itself.
- Flood erosion, landslides and repair works cannot be separated.
- Only one viewing angle (one track); steep slopes can create radar errors.
- NDVI does not see roads or buildings.
- Damage upstream, outside the study area, is not counted: the result is a minimum.
