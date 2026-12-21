# RMEP — Regulatory Model of Empty-Space Energy

**Two Scales of Energy: The Accumulation–Discharge Hypothesis of the Vacuum Medium.**
Working title: *The Ocean and the Threshold*. Base document for RMEP 6.0.

The RMEP is an alternative approach to the dark matter problem, in which the missing
gravitational contribution of galaxies is explained not by invisible particles but by a
relaxing configuration of a vacuum-like component that tracks the baryonic potential.
The frame part unites dark matter and dark energy in the behavior of a single substrate:
empty-space energy. The medium abides in its lowest state; the observable level forms as
a response to its local rearrangements, and the accumulation and discharge of excesses constitute
the mechanics that leaves the observable picture unchanged.

## About

The model is tested by fitting the regulation profile on the full sample of the SPARC catalog
(175 galaxies, 3391 data points). With an equal number of free parameters, the RMEP profile
describes the rotation curves substantially better than the standard NFW profile — 107 wins
against 31 losses, 37 ties; median χ²_red 23.2 vs 36.3. The cusp–core problem is solved without
additional physics. Key elements of the construction:

- a local vacuum component with an exponential profile ρ_0·exp(−R/α) and a flat core;
- the regulation scale α linked to the maximum rotation velocity (working assumption
  α ≈ 5 kpc·(V_max/100 km/s)^1.89; an independent check does not reproduce this specific form);
- relativistic formulation: standard GR, the condensate enters the stress-energy tensor as
  ordinary mass (Section 9);
- the prediction of a Keplerian decline of the rotation curves beyond the regulation scale —
  in 72 of 175 objects (a discriminating prediction against divergent halos);
- reproduction of the radial discrepancy–acceleration correlation (the RAR basis,
  conditional reproduction);
- the transition acceleration 0.14·a₀ matches the MOND a₀ in order of magnitude —
  without postulating the constant;
- two anchors of the frame: the energy desert (no new thresholds over 17 orders of magnitude
  between the electroweak and Planck scales) and the density gap of ~10^122 between the Planck
  density of the substrate (~5·10^113 J/m³) and the observed vacuum component (~10^-9 J/m³),
  treated as the distance between accounting levels, not as a problem;
- the mechanics of accumulation, threshold, discharge: a substrate accumulates excess energy;
  at a local threshold a discharge occurs; the discharge is redistributed so that the
  observable picture remains unchanged;
- two regimes of one substrate: dark matter (bound: condensates tied to baryonic systems) and
  dark energy (unbound: accumulation and discharge in the background);
- in cosmology the model inherits the standard background by construction (H(z), BAO, CMB);
  the discriminating power lies in structural tests (z ~ 1–2.3, the mass step of SNe Ia,
  the Sachs–Wolfe effect, DESI constraints on w(z));
- a falsifiability program: discriminating positions with refutation conditions named before
  addressing the data; none of the conditions requires resources unavailable to current surveys
  (DESI, Euclid, Roman, LSST, MUSE).

## Reading order

1. **[RMEP_frame_EN.md](RMEP_frame_EN.md)** — the frame hypothesis (6.0, "The Ocean and the
   Threshold"): the qualitative picture of the substrate, the ladders of thresholds and anchors.
   The natural starting point.
2. **[RMEP_5.0_EN_final_v5.md](RMEP_5.0_EN_final_v5.md)** — the canonical (quantitative) version,
   v5.0 (December 2026, with the clarification of Section 4.7 and the open task 7.17 on the
   explicit balance equation for the complete global cycle): the SPARC test and the program of
   discriminating checks. For the computational part.
3. **[RMEP_6.0_Sbornik_EN_final.md](RMEP_6.0_Sbornik_EN_final.md)** — the collected volume of
   version 6.0: the accumulation–discharge mechanics, the two regimes of one substrate, and the
   anchors of the frame.
4. **RMEP_7.0_dokument_final_dovodka_v2.md** — the version 7.0 document, final revision (v2).
5. RMEP_frame_RU.md and RMEP_5.0_RU.md — the Russian originals of the same documents.

## Relation between the parts

The frame and the canonical version describe one substrate at two levels of detail: the frame is
qualitative, the canonical version is quantitative. The relation is two-way and independent:
neither proves the other. The anchor numbering of the two parts is independent: "anchor 0.2" in
the frame is the ~10^122 discrepancy, "anchor 0.2" in the model is the birth of fields at a
global failure; every text specifies which numbering it uses.

## Repository structure

- `RMEP_frame_RU.md` — the frame hypothesis (RU)
- `RMEP_frame_EN.md` — the frame hypothesis (EN)
- `RMEP_5.0_RU.md` — the main work, Russian version (5.0, December 2026)
- `RMEP_5.0_EN_final_v5.md` — the English version
- `RMEP_6.0_Sbornik_v7.md` — the collected volume of version 6.0, Russian version
- `RMEP_6.0_Sbornik_EN_final.md` — the collected volume of version 6.0, English version
- `RMEP_7.0_dokument_final_dovodka_v2.md` — the version 7.0 document, final revision (v2)
- `RMEP_glossary.md` — glossary of RMEP terms
- `README.md` — the Russian version of this file
- `fit_galaxies.py` — rotation-curve fitting on the SPARC catalog (RMEP vs NFW)
- `rmep_model.py` — the regulation model (condensate profile)
- `rmep_blackhole.py` — strong-field test (Section 9.3)
- `cosmology_test.py` — cosmological checks
- `nbody_skeleton.py` — N-body simulation skeleton
- `plot_results.py` — plotting utilities
- `requirements.txt` — Python dependencies
- `figure_2_1_RU.png` — the critical isotherm: the family of energy curves and the continuous polarization curve near the critical point (σ_c ≈ 0.682; RU labels)
- `figure_2_2_RU.png` — the energy functional in three regimes and the existence threshold (RU labels)
- `figure_2_4_RU.png` — the medium memory after the explosive discharge, drainage end at 12.6 Gyr (RU labels)
- `figure_2_5_RU.png` — the dynamic hysteresis of the medium under cyclic excitation (RU labels)
- `figure_5_8_1_EN.png` — the regulation scale α on the SPARC sample: free fit of 146 galaxies vs the prediction (6.8); median ≈ 8 kpc (EN labels)
- `figure_9_1_1_EN.png` — illustration of the relativistic formulation of RMEP (four panels: condensate profile, metric at the horizon, potential, velocities)

## Figures

![Fig. 1 — The critical isotherm: the family of energy curves and the continuous polarization curve near the critical point (σ_c ≈ 0.682; RU labels)](figure_2_1_RU.png)

![Fig. 2 — The energy functional in three regimes and the existence threshold (RU labels)](figure_2_2_RU.png)

![Fig. 3 — The medium memory after the explosive discharge, drainage end at 12.6 Gyr (RU labels)](figure_2_4_RU.png)

![Fig. 4 — The dynamic hysteresis of the medium under cyclic excitation (RU labels)](figure_2_5_RU.png)

![Fig. 5 — The regulation scale α on the SPARC sample: free fit of 146 galaxies vs the prediction (6.8); median ≈ 8 kpc (EN labels)](figure_5_8_1_EN.png)

![Fig. 6 — Illustration of the relativistic formulation of RMEP: condensate profile, metric at the horizon, potential, velocities (EN labels)](figure_9_1_1_EN.png)

## Reproducing the calculations

1. Install the dependencies: `pip install -r requirements.txt`
2. Run the fitting: `python fit_galaxies.py`
3. Build the plots: `python plot_results.py`

## Status of results

| Block | Status |
|---|---|
| Galactic SPARC test: RMEP 107 : 31 vs NFW | Quantitatively tested |
| Keplerian segment of the rotation curve (72 of 175) | Quantitatively tested |
| Transition acceleration 0.14·a₀ | Quantitatively tested |
| Scaling α ≈ 5 kpc·(V_max/100)^1.89 | Working assumption |
| RAR reproduction | Conditional reproduction |
| Consistency with H(z), BAO, CMB | Consistent by construction |
| Structural tests, DESI | Predictions, awaiting data |

## Status

This is a research hypothesis, not an established theory. The frame does not replace the Standard
Model and general relativity: all measured quantities are accepted without recalculation.
Open questions are listed in the summary table of open questions (7.15) and the gap-closing
program (7.17); the program of further checks is in Section 13 of the work.

## Citation

RMEP: The Regulatory Model of Empty-Space Energy and Its Connection with Dark Matter and Dark
Energy. Version 5.0. DOI: 10.5281/zenodo.24443470 (a single Zenodo record covers the whole
corpus, including the framework part 6.0).

## License

Distributed under the terms chosen at repository creation (recommended: CC BY 4.0 for the text).
