# Relativistic Mechanics of Energy Paucity (RMEP 6.0)


---

## Table of Contents

- [Abstract](#abstract)
- [1. Foundation: Two Laws and the Derivation of the Rest Coefficient](#1-foundation-two-laws-and-the-derivation-of-the-rest-coefficient)
  - [1.1. Two Laws as the Foundation](#11-two-laws-as-the-foundation)
  - [1.2. Two Densities: the Observed and the Limiting](#12-two-densities-the-observed-and-the-limiting)
- [2. Dynamics of the Medium: Three States and Symmetry](#2-dynamics-of-the-medium-three-states-and-symmetry)
  - [2.1. Initial Conditions of the Transition](#21-initial-conditions-of-the-transition)
  - [2.2. State I. Rest](#22-state-i-rest)
  - [2.3. State II. Excitation and Crossing of the Threshold η](#23-state-ii-excitation-and-crossing-of-the-threshold-η)
  - [2.4. State III. Loss of Energy by the Ocean](#24-state-iii-loss-of-energy-by-the-ocean)
  - [2.5. Symmetry as a Derivation](#25-symmetry-as-a-derivation)
- [3. Two Regimes of One Substrate: Dark Matter and Dark Energy](#3-two-regimes-of-one-substrate-dark-matter-and-dark-energy)
  - [3.1. One Substrate — Two Regimes](#31-one-substrate--two-regimes)
  - [3.2. The Bound Regime: Dark Matter](#32-the-bound-regime-dark-matter)
  - [3.3. The Unbound Regime: Dark Energy](#33-the-unbound-regime-dark-energy)
  - [3.4. Continuity of the Series](#34-continuity-of-the-series)
- [4. Falsifiability: Refutation Criteria (K1–K6, P1–P4)](#4-falsifiability-refutation-criteria-k1k6-p1p4)
  - [4.1. The Principle and Boundaries of the Test](#41-the-principle-and-boundaries-of-the-test)
  - [4.2. Refutation Criteria](#42-refutation-criteria)
  - [4.3. Discriminating Predictions](#43-discriminating-predictions)
- [5. Comparison with ΛCDM, Quintessence and MOND](#5-comparison-with-λcdm-quintessence-and-mond)
- [6. The Boundaries of the Hypothesis](#6-the-boundaries-of-the-hypothesis)
- [7. The Verification Programme](#7-the-verification-programme)
  - [7.7. Laboratory Constraints](#77-laboratory-constraints)
- [Conclusion](#conclusion)
- [References](#references)
- [About the RMEP Series (Framework and Continuity)](#about-the-rmep-series-framework-and-continuity)

---

## About the RMEP Series (Framework and Continuity)

The present work is the third hypothesis of the RMEP series (Relativistic Mechanics of Energy Paucity). The materials of the series are gathered in a single framework — the RMEP_frame repository, where each stage is preserved as a separate file: the reader can trace how the formulations evolved from hypothesis to hypothesis and see the final consolidation.

Development of the series:

- **Hypothesis 1. "The Ocean and the Unified Substrate."** A primary energy medium (the "Ocean"), from whose output dark matter and the quantum field are born simultaneously; the gravitational field acts as the regulator of the activity of the medium, of the dark sector, of space and of the motion of galaxies.
- **Hypothesis 2. "The Gravitational Field as Regulator."** A detailed account of the governing role of the gravitational field within the same ontology; below the existence threshold only energy clumps exist, everything structured appears after the threshold.
- **RMEP 6.0 (the present work).** Consolidation of the series: a unified substrate of two regimes, the threshold η, falsifiability criteria (K1–K6), discriminating predictions (P1–P4) and a verification programme.

The logic of development leads to the next stage — RMEP 7.0 ("Return of the Fund, Regrouping of Clumps"), whose draft is being prepared separately and is not included in the present document. Thus, the RMEP_frame framework records not a single idea but a process: from an ontological picture — to a falsifiable construction with testable consequences.


---

# Abstract

Scientists have long sought to understand where everything came from and how it develops. Two reference points are firmly established: the law of energy conservation and the second law of thermodynamics hold everywhere and are obeyed at every stage of generation, while the events in which structures are born are random in character. Hence the starting thesis of this work: the progenitor of everything observable is void energy — and the world's generation by it was not a single act. The global disruption that gave rise to dark matter and the fields was a one-off event; local generation continues without interruption, and the leakage into dark energy proceeds constantly — its estimated rate is derived from measured quantities as the product of the observed dark-energy density and the Hubble parameter (E_drain ≈ 1.3×10⁻²⁷ J/(m³·s), Sec. 2.4).

The medium is built from two scales of energy. Rest energy — the Ocean: an energy field containing clumps of energy with differing spins; the fusion of clumps into a monolith is ruled out by the very difference of their spin characteristics. Vacuum energy — the manifested level, in which the progenitors of elementary particles are formed: bosons, photons, quarks, gluons, electrons. Three modes of the medium's behaviour are considered: clumps escaping beyond the confines of the energy Ocean with the formation, in vacuum energy, of progenitors of elementary particles; a state of rest of the medium; a process of energy loss by the Ocean. The single threshold in the construction is the medium's rest coefficient η ≈ 1.26×10⁻¹²³: it separates rest energy (the Ocean) from vacuum energy. The Planck level is the limit of manifestation, not a threshold; beyond this limit the known physical theories give no description, and in this domain the two laws of thermodynamics and the threshold structure of the medium operate (a model assumption, Sec. 6). Before the threshold is passed, only clumps of energy with spins exist; particles, the fields of the Standard Model and the gravitational field as an observable structure arise after the threshold, out of the progenitor medium (Sec. 2). In the disruption, the progenitors are reborn into observable elementary particles. The only structure that has remained unchanged since its birth is the electron: it has no internal constituent — a pointlike object in the Standard Model, characterised by an elementary charge, a mass of 0.511 MeV/c², spin ½ and an anomalous magnetic moment, which is explained by interaction with the virtual cloud of the field rather than by internal structure. The electron, unlike the proton, is not made of quarks.

What is proposed is a framework hypothesis, RMEP — the Relativistic Mechanics of Energy Paucity — which unites dark matter and dark energy in the behaviour of a single substrate: void energy. The medium resides in its lowest state; the observable level is formed as a response to its local rearrangements, and the accumulation and release of excesses constitute a mechanics that leaves the observable picture unchanged. Dark matter and dark energy are treated as two regimes of one substrate — bound (condensates tied to baryonic systems) and unbound (accumulation and release into the background); the difference between the regimes lies in binding, not in nature. The framework does not replace the Standard Model or general relativity: all measured quantities are accepted without recalculation; the variability of the cosmological constant according to DESI data is consistent with a dynamic medium (7.4); reference laboratory effects act as limiters, and the ~10¹²² discrepancy is treated as the distance between levels of accounting, not as a problem (1.2); the discrepancy between the Planck density of the substrate (~5×10¹¹³ J/m³) and the observed density (~10⁻⁹ J/m³) reflects the belonging of the quantities to different levels of description of one entity — the medium itself and its gravitational field as a perturbation of its state (2.3). The empirical wing — the canonical version of RMEP (RMEP 5.0) — covers the full sample of the SPARC catalogue (175 galaxies) with a fit of rotation curves; the declared advantage over the standard NFW profile at an equal number of free parameters and the resolution of the cusp–core problem belong to the empirical wing of the series (RMEP 5.0) and are subject to the verification programme (Sec. 7). The verification programme is formulated as discriminating positions with conditions of refutation named before recourse to the data; no condition requires resources inaccessible to current surveys (DESI, Euclid, Roman, LSST, MUSE) (7.3).

In the model, the fate of space is tied to the life cycle of the proton: its lifetime is the chronometer of the cycle, with an experimental lower bound of 2.4×10³⁴ years, which the Hyper-Kamiokande programme intends to improve by an order of magnitude. Electrons do not survive the cycle's finale independently: when the protons decay, the protons' charge is released into positrons, and both components — electrons and positrons — are closed by annihilation, returning into radiation without violation of charge conservation. The model leaves the outcome of the cycle as a fork — collapse, decay, or dissolution with a restart; the choice between the roads is left to observational tests; the task of the work is to indicate the direction and the criteria of discrimination, not to prejudge the outcome.

Keywords: dark matter; dark energy; vacuum energy; rest energy; clumps of energy; the medium's rest coefficient; the Planck level; the cosmological constant; the Hubble tension; framework hypothesis; galactic rotation curves; the Casimir effect; proton decay; the electron.

---

# 1. Foundation: Two Laws and the Derivation of the Rest Coefficient

## 1.1. Two Laws as the Foundation

The first law of thermodynamics — the law of energy conservation — and the second law of thermodynamics — the law of entropy increase in a closed system — are the most general laws of physics: over the entire history of observations not a single violation of either has been recorded, in contrast with many other principles that had a limited domain of applicability.

The hypothesis proposed here rests on a single assumption: these laws apply to the physical vacuum considered as a medium — including at scales where quantum field theory and general relativity, each taken separately, give no consistent description.

From the accepted assumption follow two statements, which in the present work are treated as initial:

**(A1) Energy balance (the law of energy conservation).** The vacuum cannot contain unaccounted sources and sinks of energy: any of its dynamics is a redistribution of energy between forms, not its appearance or disappearance. The total energy reserve of the medium is conserved; only the ratio between its unstructured and manifested parts changes. Note that in the quantum description of the field the contributions of individual modes of the medium to the vacuum energy have opposite signs; the near balance of the medium is thus a mutual compensation of contributions, not their absence.

**(A2) Evolution towards equilibrium (the second law).** A closed medium evolves towards a state in which energy is distributed as uniformly and as unorganisedly as possible. Structured perturbations of such a medium are energetically unfavourable: their maintenance requires the expenditure of the medium's energy on preserving organisation, so in the equilibrium state the structured share must occupy only a small part of the total energy reserve. The carriers of the diversity of microstates over which the medium "counts" its entropy are the spin degrees of freedom of the medium: the wider the available set of such degrees of freedom, the higher the equilibrium entropy and the more uniform the equilibrium state.

**Two scales of energy and a single threshold.** The medium is built from two scales of energy. Rest energy — the Ocean: an energy field containing clumps of energy with differing spins; the fusion of clumps into a monolith is ruled out by the very difference of their spin characteristics. Vacuum energy — the manifested level of the medium, in which the progenitors of elementary particles are formed (Sec. 2). The single threshold in the construction is the medium's rest coefficient η: it separates rest energy (the Ocean) from vacuum energy. The Planck level is at the same time the limit of manifestation, not a threshold: beyond this limit the known physical theories give no description, and in this domain the two laws of thermodynamics and the threshold structure of the medium operate (a model assumption, Sec. 6). Before the threshold is passed, only clumps of energy with spins exist; particles and fields as an observable structure arise exclusively after the threshold.

**Spin degrees of freedom of the medium.** Here and below we speak of the spin characteristics of the energy clumps of the medium, not of a "spin of the vacuum" as of a separate object. The spin regimes play a dual role in the dynamics of the medium — an active and a restraining one. The active role is connected with integer spins: their capacity for coherent excitations constitutes the mechanism of the medium's "boiling" — a continuous redistribution of energy between clumps that does not take the system out of balance (A1). The restraining role is connected with half-integer spins: the exclusion principle prevents the contraction of excitations into a single state, and the corresponding degeneracy pressure counteracts collapse — thus the medium holds the rest towards which it tends according to (A2). The full balance of positive and negative energy contributions is treated in the present work as a condition of the medium's quasi-equilibrium; the attribution of this mechanism to specific epochs of the early Universe remains an authorial assumption, on a par with the assumptions about the temperature and pressure of the medium.

The view of the vacuum as a medium is consistent with the established results of quantum field theory in curved spacetime: the observable "particles" are states of a continuous field, and their decomposition depends on the state of the observer (the Unruh effect, Hawking radiation); fundamental, in this view, are the field itself and its correlations. The present work develops this view further: the medium is treated as the carrier of the energy balance and of regulation, and its quasi-equilibrium state — as the basis of the observable dark components.

A corollary lying at the foundation of the entire work: the vacuum should be regarded not as a background and not as an emptiness, but as a medium in a quasi-equilibrium state — a medium that tends towards rest and holds that rest. At the same time, the total energy of the medium is large by any standard (of the order of the Planck density — the limit of manifestation), while its manifested, observable share is small. The quantitative expression of these two statements — the ratio of the manifested share to the total reserve — is derived in the next subsection as the medium's rest coefficient η — the single threshold of the present construction.

*Status of the section.* Factual content — the two laws of thermodynamics as the most general laws of physics; the QFT-in-curved-spacetime view of the primacy of the field (the Unruh effect, Hawking radiation). Assumptions — the applicability of both laws to the vacuum as a medium; the introduction of rest energy (the Ocean) and vacuum energy as two scales of one medium; the uniqueness of the threshold — the medium's rest coefficient η; the status of the Planck level as a limit, not a threshold. The consideration of the three modes of the medium's behaviour — the escape of clumps beyond the Ocean, the state of rest, the loss of energy by the Ocean — is deferred to Sec. 2. The testing of the assumptions — through the consequences of the verification programme (Sec. 7).

---

## 1.2. Two Densities: the Observed and the Limiting

**Definitions.** The total energy reserve of the medium — rest energy, the Ocean — decomposes into two forms:

    E₀ = E∞ + E_s

where E∞ is the unstructured part of the reserve (the equilibrium background of the medium, the Ocean), E_s is the structured, manifested part (vacuum energy, in which the progenitors of elementary particles are formed, Sec. 2). The ratio of the manifested share to the total reserve is defined as the medium's rest coefficient — the single threshold of the present construction:

    η ≡ E_s / E₀

**A note on notation.** Throughout the present work the symbol η denotes only the medium's rest coefficient (≈ 1.26×10⁻¹²³, derived in this section). It should not be confused with the symbol η as used in RMEP 5.0, where it stands for the radiative accretion efficiency (η ~ 0.1); the collision of notations is resolved in the series glossary (RMEP_glossary).

In density quantities:

    η = ρ_str / ρ_env

where ρ_env is the energy density of the medium (rest energy), ρ_str is the density of its structured part (vacuum energy).

**Two densities.**

*The observed density.* Astronomical observations (the microwave background, type Ia supernovae, correlations of the large-scale structure) fix the energy density of dark energy at the present epoch:

    ρ_Λ ≈ (2.3×10⁻³ eV)⁴

*The limiting density.* The natural upper scale of the medium's energetics is the Planck density — the only scale that unites gravity and quantum theory and requires no introduction of new constants:

    ρ_Pl ≈ (1.22×10¹⁹ GeV)⁴

The identification ρ_str = ρ_Λ rests on the results of observational cosmology; the choice ρ_env = ρ_Pl in the present work is an authorial assumption: the Planck scale is accepted as the limiting energetics of the medium — the limit of manifestation — and not as the result of an independent measurement.

**Properties of the rest coefficient from the two laws.**

*Statement 1 (from the first law).* The total energy reserve of the medium is conserved; exchange is possible only between the forms:

    E₀ = const,  dE_s/dt = −dE∞/dt

The structured share can grow only at the expense of the unstructured one — and vice versa. Hence follow the positivity and normalisation of the coefficient: 0 < η ≤ 1, and also its conservation in quasi-equilibrium: η = const.

*Statement 2 (from the second law).* In equilibrium the medium maximises the entropy at a given total reserve E₀. A structured configuration carries an entropy deficit ΔS > 0 relative to the equilibrium state, and its statistical weight is

    w_s = exp(−ΔS / k_B) ≪ 1

The energy share stored in the structured degrees of freedom is bounded by this weight:

    η ≤ w_s ≪ 1

*Corollary.* The combination of the two statements yields:

    0 < η ≪ 1,  η = const (in quasi-equilibrium)

The smallness of the coefficient follows from the second law, its positivity and conservation — from the first. We note separately: Statement 1 admits a variation of ρ_str in time provided there is a mutual compensation at the expense of E∞ — therefore the observable possible drift of dark energy does not contradict the construction, but constitutes one of its discriminating predictions (see Sec. 4).

**A numerical estimate.**

    η = ρ_Λ / ρ_Pl = (2.3×10⁻³ eV)⁴ / (1.22×10¹⁹ GeV)⁴ ≈ 1.26×10⁻¹²³

The obtained value satisfies the condition of Statement 2: 10⁻¹²³ ≪ 1. The well-known cosmological-constant problem — the exceptional smallness of ρ_Λ against the background of the Planck scale — has in the present scheme the status not of a paradox but of a direct consequence of the second law of thermodynamics: the structured share of the medium's energy is small not by virtue of a tuned parameter, but by virtue of the obligatoriness of equilibrium.

*A remark on spin characteristics.* The spin does not enter relations (1)–(6): the spin characteristics of the energy clumps ensure the stability of the equilibrium state (the restraint of the contraction of excitations), but not the magnitude of η. A division of roles: spin explains the stability of the rest, η gives its measure.

**Handing over the baton.** In Sec. 2 the rest coefficient η serves as the initial condition of the regulation mechanism: local configurations of the medium draw their resources from the unstructured share and are obliged to remain a small part of it — which is what is observed as the smallness of the contribution of dark matter and dark energy relative to the total reserve.

*Status of the section.* Factual content — the observed density of dark energy ρ_Λ (results of observational cosmology), the Planck density ρ_Pl as a combination of fundamental constants. Assumptions — the identification ρ_str = ρ_Λ; the choice ρ_env = ρ_Pl as the limiting energetics of the medium (the limit of manifestation); the derivability of the properties of η from the two laws of thermodynamics. The consideration of the three modes of the medium's behaviour — the escape of clumps beyond the Ocean, the state of rest, the loss of energy by the Ocean — is deferred to Sec. 2. The testing of the assumptions — through the discriminating predictions (the drift of dark energy, Sec. 4) and the verification programme (Sec. 7).

---

# 2. Dynamics of the Medium: Three States and Symmetry

## 2.1. Initial Conditions of the Transition

From Sec. 1 the model inherits the initial conditions. The total energy reserve of the medium is conserved (E₀ = const); exchange is possible only between two forms: the unstructured one (rest energy, the Ocean) and the structured one (vacuum energy) — under the condition of mutual compensation dE_s = −dE_∞ (Statement 1). The share of structured energy is set by the medium's rest coefficient η = E_s / E₀ ≈ 1.26×10⁻¹²³ (1.2) — the single threshold of the present construction. The Ocean contains energy clumps with differing spins; the fusion of clumps into a monolith is excluded by the very difference of their spin characteristics (1.1).

These conditions suffice to describe the dynamics of the medium by a finite set of states. There are three such states: rest; excitation with the clumps crossing the threshold η; loss of energy by the Ocean. Their sequence and mutual transitions are considered in the present section; the symmetry of the construction is derived in the closing subsection (2.5).

## 2.2. State I. Rest

The medium resides in a quasi-equilibrium state — the lowest one available for a given total reserve E₀ (Statement 2). The dynamics of rest does not mean immobility: the spin characteristics of the clumps ensure a continuous redistribution of energy between clumps — the "boiling" of the medium, which does not take the system out of balance (A1); half-integer spins maintain the degeneracy pressure that prevents the contraction of excitations into a single state (A2).

In the state of rest: η = const; the structured share occupies only a small part of the total reserve; there are no observable manifestations at the level of elementary particles and fields. This is the background state of the medium from which both following states start.

The structure of the Ocean. The content of the Ocean is described by four properties, each of which plays a role in the subsequent sections.

(O1) Difference in clump magnitudes. The clumps differ not only in spins but also in energy capacity. The difference in spins excludes the fusion of clumps into a monolith; the difference in magnitudes excludes the degeneration of the set into uniformity — the material of the future diversity of progenitors: from clumps of different reserves different configurations take shape (photons and quarks differ already at the level of the initial material).

(O2) Non-uniformity of distribution. The clumps are not distributed perfectly evenly: local excesses of clump density are the embryos of excitations. State II does not arrive from outside — it grows out of the nature of the Ocean itself: any local surplus is a ready launching pad for crossing the threshold.

(O3) Absence of metric. In the Ocean there is no space and time in the usual sense: the metric is born together with the manifest level, after the threshold. The Ocean is not located "somewhere" — the question "where" is inapplicable to it, since "where" itself appears later (an authorial assumption of the model, Sec. 6). This removes the question of the boundaries and volume of the Ocean: it has none.

(O4) Absence of interaction as particles. The clumps do not "collide": the mechanics of collisions arises together with particles, after the threshold. Before the threshold there exists only the redistribution of energy and spin constraints — no physics is ascribed to the Ocean that it does not yet possess.

## 2.3. State II. Excitation and Crossing of the Threshold η

Local configurations of the medium draw their resource from the unstructured share (the handing over of the baton, 1.2). The embryo of an excitation is a local excess of clump density (O2): when it reaches the threshold η, part of the clumps goes beyond the energy Ocean — it passes into vacuum energy, the manifest level of the medium. Unlike descriptions with a ladder of intermediate barriers, in the present construction there is a single barrier: crossing η transfers a clump from the Ocean to the manifest level.

In vacuum energy the progenitors of elementary particles begin to form: bosons, photons, quarks, gluons, electrons. The progenitors are clumps shaped into stable spin configurations but not yet manifested as observable particles: it is from them, not from ready-made particles, that the observable level is built. The difference in the magnitudes of the initial clumps (O1) sets the difference of the future progenitors. The excitation of the medium also gives rise to the gravitational field — as a perturbation of the state of the medium accompanying the exit and binding of clumps (1.1, 1.2).

At the disruption — the abrupt crossing of the clumps through the threshold — the progenitors re-emerge as the observable elementary particles of the Standard Model. The only structure that has remained unchanged since its birth is the electron: a point-like object without an internal constituent, characterized by the elementary charge, a mass of 0.511 MeV/c², spin ½, and an anomalous magnetic moment, which is explained by the interaction with the virtual cloud of the field, not by internal structure (the Abstract, Sec. 6).

Note the consistency with Statement 2: the configurations formed are structured, and therefore carry an entropy deficit and are bound to remain a small share of the total reserve (η ≤ w_s ≪ 1, 1.2). Hence the exit of clumps beyond the threshold does not destroy the medium but preserves its quasi-equilibrium: the emerging structures occupy a subordinate energy share — which is observed as the smallness of the dark matter contribution relative to the total reserve.

## 2.4. State III. Loss of Energy by the Ocean

The third state is the process of energy loss by the Ocean. The leakage of the structured share into the unstructured background proceeds continuously; its estimated rate is derived from measured quantities as the product of the observed dark energy density and the Hubble parameter, E_drain = ρ_Λ·H₀ ≈ 1.3×10⁻²⁷ J/(m³·s). The leakage is compensated on the side of the balance (dE_s = −dE_∞): the observed possible drift of dark energy does not contradict the construction but is its discriminating prediction (1.2, Sec. 4).

The global disruption is also connected with the leakage — a one-off event that gave rise to dark matter and fields in their observed distribution; local generation, however, continues continuously, and the release of excesses constitutes the regulation mechanism that does not alter the observed picture (the Abstract). Dark matter and dark energy are treated as two regimes of one substrate — the bound one (condensates tied to baryonic systems) and the unbound one (accumulation and release into the background); the difference between the regimes lies in binding, not in nature (Sec. 3). Baryonic systems arise after the threshold and serve as anchors of the bound regime, themselves not being part of the Ocean: contact between the levels is possible only on the manifest side of η.

## 2.5. Symmetry as a Derivation

Symmetry in the present construction is not postulated but derived from the two laws as applied to the three states.

Balance symmetry. From Statement 1 it follows that every transition has a reverse one: if the structured share grows only at the expense of the unstructured one (state II), then its decrease returns only into the unstructured one (state III). The processes of clumps crossing the threshold and of the return of energy into the Ocean are mutually reverse branches of one conserved balance; neither can proceed without compensation by the other.

Symmetry of regimes. The bound and unbound regimes of one substrate differ not in nature but in position relative to baryonic systems (2.4). The symmetry of regimes is a consequence of both regimes being described by one carrier (void energy) and one coefficient η; the transition between regimes is a redistribution within the same reserve E₀, not a change of physics.

Symmetry of the cycle. The three states close into a cycle: rest → excitation and crossing of the threshold → loss of energy by the Ocean → return to rest. The cycle conserves the total reserve (Statement 1) and minimizes the structured share in the finale (Statement 2): the final state of rest is entropically preferable to intermediate structures. Properties O1–O4 do not violate the symmetry but fit into it: difference and non-uniformity (O1, O2) act within the balance, while the absence of metric and interactions (O3, O4) keeps the Ocean from inheriting the physics of the manifest level in both directions of the cycle.

A remark on the status of conservation. The statement "the cycle conserves the total reserve" here is a verbal expression of the balance (Statement 1) applied to the sequence of states: it describes the exchange between the two forms of energy by construction of the model, not an independent physical result. The local level of conservation is provided by the standard apparatus; the claim about the balance at the scale of the complete global cycle is stronger than the formalism and requires formulation as an explicit balance equation. This is formalised in the canonical version of the series (RMEP 5.0) as the open task RMEP 7.17 (December 2026): the balance equation d(E_medium + E_DM + E_DE)/dt = −Φ_cycle and the programme of its closure (the boundary of the cycle, the connection of the flux with the mechanism of maximal breakthrough, reconciliation with the known forms of global conservation in GR). The present section uses the formulation at the level of the branches of the balance and does not claim a global statement without the stated caveat.

*Status of the section.* Factual content — the leakage rate ≈1.3×10⁻²⁷ J/(m³·s) as a product of measured quantities; the electron parameters (charge, mass, spin, anomalous magnetic moment) as facts of the Standard Model. Assumptions — the existence of clumps with spins in the Ocean; the difference of clump magnitudes and the non-uniformity of their distribution (O1, O2); the absence of metric and interactions before the threshold (O3, O4 — an authorial assumption, Sec. 6); the uniqueness of the threshold η; the formation of progenitors in vacuum energy and their re-emergence at the disruption; the birth of the gravitational field as a perturbation of the state of the medium; the one-off character of the global disruption; the continuity of the leakage. The symmetry (2.5) is a derivation from Statements 1 and 2, not an independent assumption. Verification — through the discriminating predictions (Sec. 4) and the verification programme (Sec. 7).

---

# 3. Two Regimes of One Substrate: Dark Matter and Dark Energy

## 3.1. One Substrate — Two Regimes

From Sec. 2 follows the central distinction of the present work: dark matter and dark energy are not two different substances and not two different fields, but two regimes of one substrate — the structured share of the energy reserve of the medium (E_s) that has crossed the threshold η. The difference between the regimes lies in binding, not in nature:

- **the bound regime** — clumps of the medium held near already formed baryonic systems (condensates tied to baryonic structures);
- **the unbound regime** — clumps and energy distributed in the background without attachment to baryonic systems: accumulation and release of excesses.

Both regimes are described by one carrier (void energy) and one coefficient η; the transition between regimes is a redistribution within the same reserve E₀, not a change of physics (2.5). The symmetry of the regimes is a consequence of the unity of the balance, not an independent postulate.

## 3.2. The Bound Regime: Dark Matter

The bound regime exists only on the manifest side of the threshold: baryonic systems arise after η and serve as anchors for the clumps of the medium (2.4). A clump in the bound regime does not turn into a baryon — the difference of spin characteristics excludes fusion with baryonic matter (1.1); it is held gravitationally and itself reinforces the gravitational field as its perturbation (2.3).

Consequences of the bound regime:

- **galaxy halos.** Condensates tied to baryonic systems form an extended halo around the visible matter; observed as enhanced gravity in the peripheries of galaxies;
- **rotation curves.** Flat rotation curves of galaxies are a direct manifestation of the bound regime: in the periphery the visible baryonic mass decreases, while the gravitational influence of the condensates persists. The honest test against the SPARC data (galaxies with measured rotation curves) is placed in the verification programme (Sec. 7) and a separate survey;
- **gravitational lensing.** Condensates bend light trajectories as any gravitational perturbation of the medium — without their own electromagnetic contribution: a clump is not a particle and does not shine;
- **absence of non-force interaction.** The bound regime contributes nothing to the electromagnetic, weak, and strong interactions — the carrier has no particles participating in these interactions.

## 3.3. The Unbound Regime: Dark Energy

The unbound regime is the structured share distributed in the background: accumulation of local excesses and their release. The observed density of this regime is fixed by cosmology: ρ_Λ ≈ (2.3×10⁻³ eV)⁴ (1.2).

The dynamics of the unbound regime is determined by the handing over of the baton from 1.2: the leakage of the structured share into the unstructured background proceeds continuously at an estimated rate of ≈1.3×10⁻²⁷ J/(m³·s), compensated on the side of the balance (dE_s = −dE_∞). Hence the discriminating prediction of the scheme: a possible drift of dark energy in time is not a contradiction of the model but its testable consequence; its criteria are placed in Sec. 4.

The uniqueness of the threshold η also settles the question of "two dark substances": the scheme contains no two independent entities with independent parameters — there is one reserve E₀, one share η, and two positions of the clumps relative to baryonic anchors. The number of new constants introduced by the model is one: η, and it is not fitted but derived from the measured densities and the two laws of thermodynamics (1.2).

## 3.4. Continuity of the Series

The present work — RMEP 6.0 — is the third hypothesis of the series and is built as a successor of the two preceding hypotheses. The linkage is made explicit: both hypotheses are not discarded but absorbed with refinement, while the status of each element (fact, assumption, derivation) is indicated in the "Status of the section" blocks.

**Hypothesis 1 (energy and the birth of the components).** The original thesis: the exit of energy from the "Ocean" gives rise simultaneously to dark matter and the quantum field. In RMEP 6.0 the thesis is preserved and refined: the exit of clumps beyond the threshold η (2.3) gives rise to progenitors, from which particles and fields are built, while the structured share is distributed over two regimes (3.1). The refinement removes the original ambiguity of the "birth of a field": what is born is not a field in its ready form but the material from which the field manifests itself after the threshold.

**Hypothesis 2 (the gravitational field as regulator).** The original thesis: the gravitational field controls the activity of the Ocean, the dark components, space, and the motion of galaxies. In RMEP 6.0 the thesis is preserved and refined: the gravitational field is a perturbation of the state of the medium accompanying the exit and binding of clumps (2.3); its regulatory role is the maintenance of quasi-equilibrium and the closing of the cycle (2.5). The regulation mechanism remains a postulate and is honestly flagged in the boundaries of the hypothesis (Sec. 6).

**The rotation-curve material.** A separate thesis of the series was the comparison of flat galactic rotation curves with a unified energy medium. In RMEP 6.0 this material enters the frame as its empirical wing, not as a separate hypothesis: rotation curves are the observable manifestation of the bound regime (3.2), and its connection with the unbound one is a consequence of the unity of the substrate (3.1), not a coincidence of parameters. The test — against the SPARC data in the verification programme (Sec. 7).

The outcome of the linkage: RMEP 6.0 is the third hypothesis of the series; it does not abolish the two preceding ones but consolidates them into one frame with a single threshold η, two regimes, and a derived symmetry; the divergent elements of the series hypotheses are given the status of assumptions, not facts.

*Status of the section.* Factual content — flat rotation curves of galaxies as an observational fact; gravitational lensing as a fact of general relativity; the density ρ_Λ (1.2). Assumptions — the existence of condensates tied to baryonic systems; the gravitational holding of clumps without fusion with baryons; the continuity of the accumulation and release of excesses; the inheritance of the theses of the two preceding hypotheses of the series with refinements. Verification — through the discriminating predictions (Sec. 4) and the SPARC programme (Sec. 7).

---

# 4. Falsifiability: Refutation Criteria (K1–K6, P1–P4)

## 4.1. The Principle and Boundaries of the Test

The present work claims the status of a hypothesis in the scientific sense, and is therefore obliged to indicate the observations under which it is removed. Below are listed the refutation criteria (K1–K6): each is tied to a specific element of the construction — one of the two laws of thermodynamics, the uniqueness of the threshold η, the structure of the Ocean (O1–O4), or the two regimes of one substrate (Sec. 3). If an element is refuted, the part of the model resting on it is removed together with it.

We fix the boundaries of the test honestly: the following do not refute the model but merely change its interpretation — a refinement of the numerical value of η while preserving its smallness (1.2), a concretization of the regulation mechanism postulated in Sec. 6, a terminological re-description preserving the structure "one reserve — two regimes."

## 4.2. Refutation Criteria

**K1. Dark energy drift without compensation (Statement 1).** If observations show a change in the dark energy density ρ_Λ(t) that is not compensated by a change in the unstructured share — that is, a violation of the balance dE_s = −dE_∞ with full accounting of the energy budget — the first law as applied to the medium is refuted. Note: the model not only allows but predicts the drift itself (P1); what refutes it is its form, not the fact.

**K2. Reaching the Planck scale (Statement 2).** If observations or theory show that the structured share is comparable to the total reserve of the medium (η ~ 1, ρ_str ~ ρ_Pl), the smallness η ≪ 1 ceases to be a consequence of the second law — the key numerical derivation of 1.2 is refuted.

**K3. A ladder of intermediate barriers (uniqueness of the threshold).** If the existence of a qualitatively different transition inside the Ocean is established — an intermediate level between the clumps and the progenitors, that is, a ladder of barriers between rest and the manifest level — the thesis of the uniqueness of the threshold η (2.1, 2.3) is removed. The observational trace of such a level: the non-reducibility of the progenitor spectrum to two positions of the clumps relative to a single barrier.

**K4. Halos without baryonic anchors (the bound regime).** If a gravitational halo or lensing is discovered in a region where baryonic systems are absent (mass without an anchor), or, conversely, it is established that flat rotation curves do not correlate with the distribution of baryonic matter (a violation of the "condensate — anchor" link), the bound regime in its present form is refuted (3.2). The test — against the SPARC data (Sec. 7).

**K5. A dark matter particle (absence of particles).** If direct detection yields a dark matter particle participating in non-force interactions (weak, electromagnetic), the thesis "the carrier has no particles" (3.2) is removed: the substrate turns out to be a set of particles, not clumps of the medium.

**K6. Two independent dark entities (one substrate).** If it is shown that dark matter and dark energy are independent carriers with independent parameters not reducible to one reserve E₀ and one coefficient η (two different equations of state in the absence of a transition between regimes), the central principle of Sec. 3 — "two regimes of one substrate" — is refuted (3.1).

## 4.3. Discriminating Predictions

In addition to the refutation criteria, the model yields predictions that distinguish it from alternative schemes (the comparison — Sec. 5):

**P1. A slow drift of ρ_Λ with conservation of the sum.** The dark energy density may change in time, but in such a way that the change of the structured share is compensated by the unstructured one (dE_s = −dE_∞). This distinguishes the model from the scheme with a rigid cosmological constant (w = −1, drift forbidden) and brings it closer to the observed indications of a possible evolution of dark energy (DESI; the exact reference — to be finalized at assembly, Sec. 7). The observational criterion — monitoring of w(z) with simultaneous control of the full budget.

**P2. Correlation of halos with the baryonic distribution.** The bound regime exists only where there is an anchor: gravitational halos and lensing must trace baryonic systems. This distinguishes the model from ΛCDM, where dark matter is distributed independently of the baryons (bound to them only gravitationally).

**P3. A null result of direct detection.** Since the carrier of the bound regime has no particles, direct dark matter detectors will yield a null result at arbitrarily high sensitivity. This distinguishes the model from all WIMP and axion schemes and makes the direct-search programme itself the decisive experiment for K5.

**P4. Constancy of η in quasi-equilibrium.** The rest coefficient η = const while preserving the smallness 10⁻¹²³ (1.2): any changes of ρ_str in time (P1) remain many orders of magnitude below the Planck scale. A sharp growth of the structured share in the absence of catastrophic events would remove both P4 and Statement 2 (K2).

Note the consistency: P1 is compatible with the current DESI data; P2 and P3 are testable on existing and forthcoming instruments (SPARC, direct detectors, Sec. 7); the discriminating power of the scheme lies in the totality, not in individual predictions, each of which alone admits an evasive re-description.

*Status of the section.* Factual content — the DESI observational indications of a possible evolution of dark energy (the reference is to be specified); the direct dark matter search programme as the decisive experiment for K5. Assumptions — the interpretation of the non-force interaction of clumps as the absence of a contribution to the weak and electromagnetic interactions; the treatment of the halo correlation with baryons as a consequence of anchoring (3.2). What does not refute the model — a refinement of the numerical value of η while preserving smallness; a concretization of the regulation mechanism (Sec. 6); terminological re-descriptions preserving the structure "one reserve — two regimes." Verification — the verification programme (Sec. 7).

---

# 5. Comparison with ΛCDM, Quintessence and MOND

## 5.1. The Principle of Comparison

The comparison proceeds along four criteria derived from the construction itself:

- the number of new entities the model introduces beyond the known ones;
- the origin of the key parameter — fitting or derivation from laws;
- the discriminating predictions P1–P4 (Sec. 4);
- resilience to the refutation criteria K1–K6 (Sec. 4).

The comparison does not claim a verdict of superiority: ΛCDM is the operating standard that has withstood decades of testing; the aim of the present section is to show where the positions of the schemes are distinguishable by observations, and to record which data decide the dispute (Sec. 7).

## 5.2. Comparison with ΛCDM

ΛCDM describes the dark sector by two independent entities: cold dark matter (a particle beyond the Standard Model, not detected by direct search) and the cosmological constant Λ (a constant introduced into the Einstein equations without a mechanism of origin). Both quantities are fitted to the data of the cosmic microwave background; the theoretical explanation of their scales is an open problem (the cosmological constant problem, 1.2).

RMEP 6.0, in the same field of data, introduces one entity — the rest coefficient η — while dark matter and dark energy are obtained as two regimes of one substrate (3.1), inherited from hypothesis 1: the crossing of energy beyond the threshold gives rise to a single dark background, which then splits into the bound and unbound regimes according to the position relative to the baryonic anchors.

Points of difference:

- **direct detection.** ΛCDM predicts the existence of a dark matter particle; RMEP 6.0 — its absence (P3). Direct detectors provide the decisive argument in favour of one of the schemes (K5);
- **the correlation of halos with baryons.** In ΛCDM dark matter is distributed independently of the baryons (bound to them only gravitationally); in RMEP 6.0 the bound regime must trace the baryonic anchors (P2). Weak lensing and the weak gravitational redshift of galaxies provide the test;
- **the drift of dark energy.** Λ with w = −1 forbids the drift; RMEP 6.0 admits it with the condition of compensation (P1). DESI observations are a common field of test for both schemes;
- **the strength of the position.** ΛCDM reproduces the spectrum of the cosmic microwave background and the growth of structure in a single consistent calculation; RMEP 6.0 must reproduce the same data through two regimes — this is an open task of the verification programme (Sec. 7), and until it is solved the comparison is honestly regarded as incomplete.

## 5.3. Comparison with Quintessence

Quintessence explains a possible drift of dark energy by introducing a new scalar field with a fitted potential. RMEP 6.0 arrives at the same prediction (a drift of ρ_Λ, P1) without a new field: the drift is a consequence of the balance dE_s = −dE_∞ (Statement 1) and of the handing over of the baton (1.2), inherited from hypothesis 1.

The difference is fundamental for the number of entities: quintessence adds a field and its potential (at least two new elements); RMEP 6.0 — none. The observational field is common — the monitoring of w(z); the discriminating quantity is the budget: a model with the balance requires the drift to proceed with compensation in the unstructured share, while a field with an arbitrary potential carries no such requirement. This is precisely the discriminating criterion beyond the mere fact of the drift (K1).

## 5.4. Comparison with MOND

MOND explains flat rotation curves by a modification of the law of gravity at low accelerations — without dark matter as substance. RMEP 6.0 explains the same fact by the bound regime: condensates tied to the baryonic anchors (3.2) — the legacy of hypothesis 2, in which the gravitational field governs the distribution of the dark substrate and the motion of galaxies.

Points of difference:

- **clusters of galaxies.** MOND faces known difficulties at the level of clusters: the modification of gravity does not reproduce gravitational lensing without additional components. The bound regime gives lensing automatically — condensates bend light as any gravitational perturbation (3.2);
- **cosmology.** MOND contains no dark energy; RMEP 6.0 describes both dark components by one substrate (3.1) — a structural advantage over any scheme that explains matter alone;
- **a relativistic basis.** MOND possesses no commonly accepted relativistic generalisation consistent with all the data; RMEP 6.0 operates in terms of the state of the medium, but its relativistic formalisation is an open task (Sec. 6, the boundaries);
- **the common field.** Both schemes agree with the SPARC data at the level of galaxies; the discriminating strength lies in the scale of clusters and lensing, where the bound regime and MOND diverge in a testable manner.

## 5.5. Summary Table

| Criterion | ΛCDM | Quintessence | MOND | RMEP 6.0 |
|---|---|---|---|---|
| New entities | a DM particle + Λ | a scalar field + potential | a modification of gravity | one: η |
| Origin of the parameter | fitting | fitting of the potential | the choice of the function μ(a) | derivation from the two laws and the densities |
| Dark matter | a particle | a particle | absent | the bound regime of clumps |
| Dark energy | Λ = const | a dynamic field | absent | the unbound regime |
| The drift of w(z) | forbidden | possible | — | possible with compensation |
| Direct particle search | expects a signal | expects a signal | not applicable | predicts a null result |
| Lensing | yes | yes | hampered | yes (condensates) |

The upshot of the comparison: RMEP 6.0 wins in the economy of entities and in the derivability of the parameter, and loses to ΛCDM in the degree of elaboration of the cosmological spectrum — and is obliged to close this gap by the verification programme (Sec. 7). The schemes are distinguishable by observations: direct search (P3, K5), the correlation of halos with baryons (P2), the monitoring of w(z) with budget control (P1, K1).

*Status of the section.* Factual content — the structure of ΛCDM (two independent dark components), the difficulties of MOND at the level of clusters, the absence of a commonly recognised relativistic generalisation of MOND. Assumptions — the treatment of the condensates as a sufficient source of lensing; the transfer of the regulatory role of the gravitational field from hypothesis 2 to the bound regime. The comparison is not complete until the verification programme is carried out (Sec. 7); ΛCDM is regarded as the operating standard until the data show otherwise.

---

# 6. The Boundaries of the Hypothesis

## 6.1. The Purpose of the Section

The present section records the limits of applicability of the construction: what in the model is an assumption, what is not described in principle, which questions remain open, and where the claims of the work end. The section is built as a list of limitations, not as a summary of achievements: the clearer the boundaries, the more reliable the testable part (Secs. 4, 7).

## 6.2. The Assumptions of the Model

A list of the assumptions without which the construction does not work; each element is derived from the preceding sections and is marked as an assumption, not as a fact:

1. **The existence of energy clumps with spins in the Ocean** (1.1, 2.2). The principal carrier of the unstructured share is an assumption about the form in which rest energy exists before the threshold.
2. **The properties O1–O4 of the Ocean** (2.2): the difference in the magnitudes of the clumps, the non-uniformity of the distribution, the absence of a metric, the absence of interaction as particles. O3 and O4 are the strongest assumptions: they deprive the Ocean of familiar physics and are not amenable to direct testing.
3. **The uniqueness of the threshold η** (2.1, 2.3): the transition between the unstructured and structured forms proceeds through a single barrier, without intermediate levels.
4. **The formation of the progenitors and their rebirth at the disruption** (2.3): the mechanism by which the clumps are shaped into stable spin configurations is described verbally; a quantitative theory of this mechanism lies beyond the scope of the present work.
5. **The birth of the gravitational field as a perturbation of the state of the medium** (2.3, hypothesis 2): the regulatory role of the field is asserted, but the mechanism of regulation remains a postulate — it is not derived from deeper principles within the framework.
6. **The one-off character of the global disruption** (2.4): the event that gave rise to the observed distribution of the dark components occurred once; repeated global disruptions in the present epoch are not assumed.
7. **The drift of dark energy as a consequence of the balance** (1.2, P1): the treatment of a possible evolution of ρ_Λ through the compensation dE_s = −dE_∞ is an interpretation of observational indications, not an established measurement.

## 6.3. The Bedrock of Description

The present work carries the description down to bedrock: the Planck limit of manifestation, beyond which the known physical theories provide no description. Beyond this bedrock the model leaves not an emptiness, but the operation of the two laws of thermodynamics and of the threshold structure of the medium: the balance is preserved, and entropy governs the return to rest. By a plausible assumption, beyond the limit other laws of physics operate as well — laws not yet known to or understood by science; the present scheme does not describe them, but records that they do not abolish the balance and entropy, and must agree with them. The concrete road beyond the bedrock — collapse, decay, or dissolution with a restart — remains a fork distinguishable by observations; the task of the hypothesis is not to prejudge the outcome, but to show that beyond the bedrock there is not an emptiness, but a continuation of the same mechanics under unexplored laws.

The fate of the manifested level is the subject of the planned concluding work of the series (RMEP 7.0): the exhaustion of the structured share, its return into the Ocean, and the transition to the stage of the birth of new clumps; the present framework sets constraints for that work, but not the outcome.

## 6.4. What Remains Beyond the Scope

A list of the tasks the work deliberately does not solve, in order to preserve the status of "a hypothesis with testable criteria" rather than a theory of everything:

- **a quantitative theory of the progenitors:** the calculation of the spectrum of masses and charges of particles from the properties of the clumps is an open task, not solved in the present work;
- **a relativistic formalisation:** bringing the construction into a form compatible with the mathematical apparatus of general relativity and quantum field theory — a necessary step for publication in a peer-reviewed journal, but not accomplished within the present version;
- **the reproduction of the cosmic microwave background spectrum and the growth of structure:** ΛCDM agrees these data in a single calculation; their reproduction through two regimes is an open task of the verification programme (5.2, Sec. 7);
- **the mechanism of regulation by the gravitational field:** a postulate, not a derivation;
- **the description beyond the Planck scale:** the physics beyond the bedrock is not constructed (6.3);
- **an experimental programme:** the present work contains no new measurements; it formulates predictions testable by existing and planned instruments (Sec. 7).

## 6.5. The Limits of the Claims

The construction claims three things and does not claim a fourth.

It claims: (1) a self-consistent framework in which dark matter and dark energy are one substrate in two regimes, and the key parameter is derived from measured quantities and the two laws of thermodynamics, without fitting; (2) falsifiability — a list of refutation criteria and discriminating predictions that distinguish the model from the operating alternatives (Sec. 4); (3) continuity — an explicit tying to the two preceding hypotheses of the series with the preservation of their theses in a refined form (3.4).

It does not claim: to replace the operating standard. ΛCDM remains the working scheme of cosmology until the verification programme (Sec. 7) shows that the schemes are distinguishable by the data; the comparison in Sec. 5 is honestly recorded as incomplete. The present work is a hypothesis with well-considered boundaries, not a theory; its strength lies in the honesty of the assumptions and in the testability of the consequences.

*Status of the section.* The content of the section is, by definition, a meta-level: here the statuses of the elements established in the preceding sections are recorded, not new facts. The assumptions of 6.2 correspond to the "statuses of the sections" 1–5; the paragraph on the bedrock (6.3) contains the authorial assumption of the existence of unknown laws beyond the limit — with the proviso of their consistency with the balance and entropy. Verification — the verification programme (Sec. 7).

---

# 7. The Verification Programme

## 7.1. The Principle of the Programme

The verification programme translates the refutation criteria (K1–K6, Sec. 4) and the discriminating predictions (P1–P4) into observational tasks, with the instrument, the observable quantity and the outcome specified. Each item of the programme is tied to a concrete element of the construction: the programme tests the model, not its mood. The zero point of the programme is the formulation of which result counts as confirmation, which as refutation, and which as an imprecise description requiring a revision of the interpretation without a change of structure.

## 7.2. The Test by Galaxy Rotation Curves (SPARC)

Task: to test the bound regime — the thesis of the tying of the condensates to baryonic systems (3.2, P2).

Instrument: the SPARC catalogue (Lelli et al., 2016) — 175 galaxies with measured rotation curves and photometry of the baryonic matter.

Procedure: a correlation analysis between the plane of the rotation curves and the distribution of the baryons: it is checked that the observed peripheral gravity follows the baryonic distribution, and does not exist independently of it.

Confirmation: the rotation curves trace the baryonic distribution in accordance with the prediction P2.
Refutation: a revealed systematic non-correlation of the flat segments with the baryons — the bound regime is removed in its present form (K4).
The quantitative fit of the rotation curves (the empirical wing of the series) is carried out in RMEP 5.0; within the present framework the test is the correlation analysis of P2.

Caveat: the agreement with SPARC by itself does not prove the model — the same data agree with MOND and with ΛCDM fittings as well; the discriminating strength lies in the combination with the other items.

## 7.3. Direct Detector Search

Task: to test the thesis of the absence of particles in the dark substrate (3.2, P3).

Instruments: the operating and planned direct-search detectors (cryogenic, scintillation, helium targets, etc.).

Confirmation: a null result at a growing sensitivity — consistent with the model and, at the same time, narrowing down the WIMP and axion schemes.
Refutation: the registration of a particle entering into non-force interactions (weak, electromagnetic) — the thesis "the carrier has no particles" is removed (K5), and the substrate is recognised as a set of particles.
Remark: a null result does not exclude a carrier of a different type; the model relies on the accumulated statistics of nulls, not on a single experiment.

## 7.4. The Monitoring of the Drift of Dark Energy (DESI)

Task: to test P1 — a possible drift of the density of dark energy with the conservation of the full budget (dE_s = −dE_∞).

Instrument: the DESI measurements (baryon acoustic oscillations, indications of a possible evolution of w(z); the exact reference to the DESI publication — at the final assembly).

Confirmation: a recorded drift of w(z) with control of the full energy budget.
Refutation: a drift without compensation in the unstructured share — a violation of the balance (K1).
Caveat: the control of the full budget is a fundamental difficulty of the measurements; until it is achieved, the result belongs to the category "an imprecise description" and requires a revision of the interpretation, not an immediate refutation.

## 7.5. The Cosmic Microwave Background Spectrum and the Growth of Structure

Task: to reproduce the agreement with the cosmic microwave background and with the growth of large-scale structure through two regimes of one substrate (5.2).

Instruments: the Planck data and the catalogues of the large surveys; a quantitative model — in the course of the work's development.

Status: an open task. Until it is solved, the comparison with ΛCDM (5.2) remains incomplete, and the model — a hypothesis without full cosmological consistency. The programme does not conceal this gap: it is recorded in the limits of the claims (6.5).

## 7.6. Summary Table of the Programme

| Item | Element of the model | Instrument | Confirmation | Refutation |
|---|---|---|---|---|
| P2, K4 | the bound regime | SPARC | correlation with the baryons | systematic non-correlation |
| P3, K5 | the absence of particles | direct detectors | a null result | the registration of a particle |
| P1, K1 | the balance dE_s = −dE_∞ | DESI | a drift with compensation | a drift without compensation |
| P4, K2 | the smallness and constancy of η | DESI, budget control | η ~ 10⁻¹²³ stable | the growth of η to the Planck scale |
| 5.2 | the cosmic microwave background spectrum | Planck, surveys | reproduction through two regimes | — (an open task) |

The upshot: the programme tests the model by three decisive tasks and one task not yet accessible; the discriminating strength lies in the totality of the outcomes, not in any single item.

*Status of the section.* Factual content — the existence of the SPARC catalogue, of the programme of direct detector search, of the DESI measurements. Assumptions — the treatment of null results as a confirmation of the absence of particles (not as a lack of sensitivity); the controllability of the full energy budget by observations. Verification — the programme itself; the coordination with the refutation criteria — Sec. 4.

---

## 7.7. Laboratory Constraints

Laboratory effects within RMEP act as limiters, not as props: any consequence of the model in the domain of vacuum energy must not contradict the measured laboratory results. A limiter cuts off options but does not confirm the hypothesis — the same rule of honest testing as in Secs. 4 and 7.1.

The principal example is the Casimir effect. The measured force of attraction between conducting plates at tabletop scales sets an upper limit on the possible corrections to the vacuum energy in this domain: any version of the framework that yields, at the tabletop scale, a noticeable departure from the measured effect is discarded.

The current state of this domain: a precision measurement of the reflection of low-frequency s-polarised evanescent waves from a metal plate revealed a quantitative and qualitative discrepancy with the standard Drude response function of the metal [10] — the same domain of evanescent waves is responsible for the long-standing discrepancy between theory and the measurements of the Casimir force ("the Casimir puzzle"). For the framework this means that the physics of the vacuum–matter interaction at the laboratory scale is not yet settled: the limiter exists, but its exact form is the subject of current experimental work. The attribution of the laboratory effects to limiters, rather than to props, remains correct.

Status of the subsection: restrictive. The framework gives no quantitative predictions in the laboratory domain; the condition of consistency is the absence of contradiction with the measured effects, including the Casimir force.

---

# Conclusion

The present work has built a framework in which dark matter and dark energy are not two entities but two regimes of one substrate: the structured share of the energy reserve of the medium that has passed beyond a single threshold η. The construction rests on the two laws of thermodynamics and introduces no new constants: the rest coefficient η ≈ 1.26×10⁻¹²³ is derived from measured densities, not fitted.

The key elements of the framework:

- **a medium with two forms of energy.** The unstructured (rest energy, the Ocean) and structured (vacuum energy) shares are linked by the conservation of the full reserve E₀ = const with mutual compensation dE_s = −dE_∞ (Statement 1, Sec. 1);
- **an Ocean with four properties.** The clumps differ in spins and magnitudes (O1); they are distributed non-uniformly — local excesses are the embryos of excitations (O2); a metric and interaction as particles are absent in the Ocean (O3, O4) and are born together with the manifested level (Sec. 2);
- **three states and a derived symmetry.** Rest, excitation with the crossing of the threshold, and the loss of energy by the Ocean close into a cycle; the symmetry of the construction is derived from the two laws, not postulated (2.5);
- **two regimes of one substrate.** The bound regime (condensates at the baryonic anchors) provides the halos, the flat rotation curves and lensing; the unbound regime provides dark energy with a possible drift (Sec. 3);
- **falsifiability.** Six refutation criteria and four discriminating predictions, including the null result of direct detector search (P3) — the boldest and the most testable element of the construction (Sec. 4);
- **an honest comparison.** RMEP 6.0 wins in the economy of entities and loses to ΛCDM in the elaboration of the cosmological spectrum; the gap is recorded as an open task of the verification programme (Secs. 5, 7);
- **the boundaries.** The assumptions are listed explicitly; beyond the Planck bedrock the model records a continuation of the same mechanics — the balance and entropy — and admits unknown laws that must agree with them (Sec. 6).

The tying to the series: the two preceding hypotheses are not discarded but absorbed with refinement — their theses are preserved in a refined form (3.4), and the material on the rotation curves of galaxies enters the framework as the empirical wing. RMEP 6.0 is the working, concluding version of the framework; the planned concluding work of the series (RMEP 7.0) concerns the fate of the manifested level: the exhaustion of the structured share, its return into the Ocean, and the transition to the stage of the birth of new clumps. The present framework sets constraints for that work, but not the outcome: the concrete road — collapse, decay, or dissolution with a restart — remains a fork distinguishable by observations.

The final position of the work: a hypothesis with well-considered boundaries, testable criteria and a minimal number of new entities — not a replacement of the operating standard, but a claim to a distinguishable comparison with it. ΛCDM remains the working scheme until the data distinguish the schemes; the task of the coming years — the verification programme — will show whether they are distinguishable at all.

---

# References

The list is given as of the draft version; the exact publication details and numbering are to be refined at the final assembly of the unified document.

1. Planck Collaboration. Planck 2018 results. VI. Cosmological parameters // Astronomy & Astrophysics. 2020. Vol. 641. A6.
2. Lelli F., McGaugh S. S., Schombert J. M., Pawlowski M. S. SPARC: The Spitzer Photometry and Accurate Rotation Curves // The Astrophysical Journal Supplement Series. 2016. Vol. 230. P. 18.
3. McGaugh S. S., Lelli F., Schombert J. M. Radial Acceleration Relation in Rotationally Supported Galaxies // Physical Review Letters. 2016. Vol. 117. 201101.
4. Adame A. G. et al. (DESI Collaboration). DESI 2024: Baryon Acoustic Oscillations with the full shape / the results on a possible evolution of the equation of state of dark energy — the exact reference to be refined.
5. Zwicky F. Die Rotverschiebung von extragalaktischen Nebeln // Helvetica Physica Acta. 1933. Vol. 6. P. 110–127.
6. Rubin V. C., Ford W. K. Rotation of the Andromeda Nebula from a Spectroscopic Survey of Emission Regions // The Astrophysical Journal. 1970. Vol. 159. P. 379.
7. Weinberg S. The Cosmological Constant Problem // Reviews of Modern Physics. 1989. Vol. 61. P. 1–23.
8. Milgrom M. A Modification of the Newtonian Dynamics as a Possible Alternative to the Hidden Mass Hypothesis // The Astrophysical Journal. 1983. Vol. 270. P. 365.
9. Peebles P. J. E., Ratra B. The cosmological constant and dark energy // Reviews of Modern Physics. 2003. Vol. 75. P. 559–606.

10. Dhital M., Klimchitskaya G. L., Mostepanenko V. M., Mohideen U. Precise experimental investigation of the reflection properties caused by s-polarized evanescent waves and the Casimir puzzle // Physical Review A. 2026. DOI: 10.1103/3xtg-1bdt (accepted 17.11.2026).
11. Dhital M., Klimchitskaya G. L., Mostepanenko V. M., Mohideen U. Measurement of the unusual dielectric response to low-frequency s-polarized evanescent waves in metals with implications for the Casimir effect // EPL (Europhysics Letters). 2025. Vol. 151. 26002.

*Note.* Items 1–11 cover the facts on which the construction rests: the measured densities, the SPARC catalogue, the link between the baryonic distribution and the rotation curves, the DESI indications of a possible evolution of dark energy, the history of the cosmological constant problem, and the status of MOND. The list does not claim completeness of the review; at the final assembly, works on direct detector search and current reviews of the dark sector are added. Items 10–11 — recent precision measurements of the response of metals to evanescent waves and their connection with the Casimir puzzle: the prop of subsection 7.7.
