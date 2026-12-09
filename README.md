# TNG50 Stellar Bars & Interaction History Pipeline

Python analysis pipeline developed for my M.Sc. thesis in Astronomy at Universidad de La Serena (Chile), investigating the origin and evolution of stellar bars in disk galaxies using the **IllustrisTNG (TNG50-1)** cosmological magnetohydrodynamical simulation.

This codebase supports the manuscript in preparation:  
***INTERBARS: Stellar bars in interacting galaxies — Tracing the role of interactions in bar formation with the TNG50 simulation*** (Ramírez Calderón, I., Cuomo, V., et al., *target journal: Astronomy & Astrophysics*).

---

## Scientific Overview

Stellar bars can form spontaneously through internal disk instabilities (secular evolution) or be triggered by external gravitational perturbations (mergers and flybys). Once mature, bars of different origins exhibit strong morphological degeneracy. This pipeline tracks barred disk galaxies across cosmic time in TNG50-1 to disentangle internally driven bars from interaction-induced bars and characterize their divergent evolutionary tracks.

## Main Modules

* **`alignment.py`** — Centers and rotates stellar and gas particle distributions into face-on and edge-on projections using the angular momentum vector of the stellar disk.
* **`fourier_analysis.py`** — Computes azimuthal Fourier decompositions of the stellar surface density to measure bar strength ($A_2$), phase angle ($\phi_2$), and bar length across snapshots.
* **`merger_kdtree.py`** — Reconstructs galaxy interaction histories (mergers and flybys) across TNG50-1 snapshots using spatial KD-Trees to identify close companions and tidal perturbations.
* **`gas_inflow_qm.py`** — Quantifies non-circular gas inflows ($Q_m$) and radial gas distributions to link bar formation mechanisms with central gas fueling.

## Requirements

* Python 3.9+
* `numpy`
* `scipy`
* `astropy`
* `pandas`
* `matplotlib`
* `h5py`

Install dependencies with:

```bash
pip install -r requirements.txt
```

## Note on Simulation Data

Raw TNG50-1 snapshot files (`.hdf5`) and unpublished research catalogs are not included in this repository due to file size and ongoing publication work. Public IllustrisTNG data can be accessed via the [IllustrisTNG Project](https://www.tng-project.org/).

## Contact

**Isidora Ramírez Calderón**  
M.Sc. Candidate in Astronomy, Universidad de La Serena (ULS)  
Email: `isidora.ramirezcalderon@gmail.com`
