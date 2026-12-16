
# RMEP — Regulatory Model of Empty-Space Energy

**Two Scales of Energy: The Accumulation–Discharge Hypothesis of the Vacuum Medium**
Working title: *The Ocean and the Threshold*. Base document for RMEP 6.0.

## About

The RMEP is a frame hypothesis that unites dark matter and dark energy in the behavior of a single
substrate: empty-space energy. The medium abides in its lowest state; the observable level forms as
a response to its local rearrangements, and the accumulation and discharge of excesses constitute
the mechanics that leaves the observable picture unchanged.

Key elements of the construction:

- **Two anchors** — the energy desert (no new thresholds over 17 orders of magnitude between the
  electroweak and Planck scales) and the density gap of ~10^122 between the Planck density of the
  substrate (~5·10^113 J/m³) and the observed vacuum component (~10^-9 J/m³), treated as the
  distance between accounting levels, not as a problem.
- **Mechanics** — accumulation, threshold, discharge: a substrate (the foam of spacetime) accumulates
  excess energy; at a local threshold a discharge occurs; the discharge is redistributed so that the
  observable picture remains unchanged.
- **Two regimes of one substrate** — dark matter (bound: condensates tied to baryonic systems) and
  dark energy (unbound: accumulation and discharge in the background).
- **Falsifiable program** — discriminating positions with refutation conditions named before
  addressing the data; none of the conditions requires resources unavailable to current surveys
  (DESI, Euclid, Roman, LSST, MUSE).

## Reading order


1. **[RMEP_6.0_Sbornik_EN_final.md](RMEP_6.0_Sbornik_EN_final.md)** — the main document: the full RMEP 6.0 collection (abstract, sections 1–7, conclusion, references).
2. **[RMEP_6.0_Sbornik_v7.md](RMEP_6.0_Sbornik_v7.md)** — the same collection, Russian version.
3. **[RMEP_frame_EN.md](RMEP_frame_EN.md)** — the frame hypothesis, English translation ("The Ocean and the Threshold").
4. **[RMEP_frame_RU.md](RMEP_frame_RU.md)** — the frame hypothesis, Russian original.
5. **[RMEP_5.0_EN_final_v2.md](RMEP_5.0_EN_final_v2.md)** — the canonical (quantitative) version of the RMEP, v5.0 (English).
6. **[RMEP_5.0_RU.md](RMEP_5.0_RU.md)** — the canonical (quantitative) version, Russian original.


The RMEP 6.0 collection unites both levels in one document (abstract, sections 1–7, conclusion, references). The frame and the canonical version describe one substrate at two levels of detail: the frame is
qualitative, the canonical version is quantitative. They are independent parts of one construction:
neither proves the other — both rest on the same class of empirical objects.

## Code

| File | Description |
|---|---|
| `rmep_model.py` | Core RMEP model: condensate density profile with a flat core |
| `fit_galaxies.py` | Rotation-curve fitting on the SPARC catalog (175 galaxies, 3391 points) |
| `cosmology_test.py` | Cosmological checks (background consistency) |
| `nbody_skeleton.py` | N-body simulation skeleton |
| `rmep_blackhole.py` | Black-hole sector checks |
| `plot_results.py` | Plotting utilities |
| `requirements.txt` | Python dependencies |

## Key empirical result

Test on the full sample of the SPARC catalog: with an equal number of free parameters, the RMEP
profile describes the rotation curves substantially better than the standard NFW profile —
107 wins against 31 losses, 37 ties; median χ²_red 23.2 vs 36.3. The cusp–core problem is solved
without additional physics, and a finite total regulation mass yields a Keplerian segment of the
rotation curve in 72 of 175 objects (a discriminating prediction against divergent halos).

| Figure | Description |
|---|---|
| `figure_5_8_1.png` | Illustration from the frame document |
| `figure_9_1_1.png` | Illustration from the canonical version |

## Status

This is a research hypothesis, not an established theory. The frame does not replace the Standard
Model and general relativity: all measured quantities are accepted without recalculation.

## Citation

If you use this work, please cite the relevant Zenodo record:

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25241977-blue)](https://doi.org/10.5281/zenodo.25241977)
*Version 6.0 (current)*

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24443470-blue)](https://doi.org/10.5281/zenodo.24443470)
*Version 5.0*

To cite the latest version regardless of updates, use the concept DOI:
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24443469-blue)](https://doi.org/10.5281/zenodo.24443469)

## License

Distributed under the terms chosen at repository creation (recommended: CC BY 4.0 for the text).

## Documents

- **RMEP_6.0_Sbornik_v7.md** — Russian version: full collection (abstract, sections 1–7, conclusion, references)
- **RMEP_6.0_Sbornik_EN_final.md** — English version (translation of the same collection)
