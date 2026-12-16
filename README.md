# OpenBind Blind Challenge 1: structure prediction workflow (Zika NS2B-NS3 protease)

A general description of the workflow used to predict 400 protein-ligand complexes
(322 lead-like compounds and 78 fragments) for the OpenBind blind challenge.
This repository describes the approach only. It contains no challenge data, structures or results.

## Overview

| Step | What | Tools |
|---|---|---|
| 1. Target analysis | Survey of public NS2B-NS3 structures, classified by conformation (closed vs open); closed construct chosen. Query ligands compared with known PDB ligands (multi-fingerprint consensus and spectral clustering) and fragments linked to their parent compounds. | Python, RDKit, gemmi |
| 2. Solvent mapping | Mixed-solvent MD of the apo protein (three probe mixtures, three replicas each) to map interaction hot spots; hot spots clustered into pockets and used to define the docking cavity and pharmacophore restraints. | MDMix, Amber, cpptraj |
| 3. Ligand preparation | Protonation at pH 4.8, tautomers and up to 5 conformers per compound; stereochemistry kept as given. | Schrödinger LigPrep/Epik, RDKit |
| 4. Docking | Restrained docking into four closed-state receptors (MOE-protonated, superposed), 20 runs per conformer, top poses ranked by interaction score. Cross-docking of known crystal ligands used as a positive control. | rDock |
| 5. Pose filtering and stability | Poses kept if the ligand contacts the Gly151 backbone carbonyl; stability of that contact assessed with Dynamic Undocking (WQB: low = labile, high = stable). Best pose per compound chosen by WQB. | OpenDUck, Amber |
| 6. Assembly | Complexes superposed on the reference structure (29HN), written as protein + ligand PDB files. Fragments follow a separate route based on their parent crystal ligands. | RDKit, Python |
| 7. Checks and refinement | Ligand connectivity against the expected SMILES and PoseBusters checks; poses with close protein contacts refined by a short restrained minimisation. | RDKit, PoseBusters, Amber |

## Notes
- Receptors: 7h1t, 7h2c, 7i9o, 7ia4 (closed state), aligned to a common frame.
- DUck settings: chunk cutoff 10 Å, gaff2 / amber14 / TIP3P, 0.1 M salt, HMR, 10 SMD cycles at 300 K and 325 K.
- rDock and the DUck jobs were run on an HPC cluster (CPU and GPU nodes).

Scripts and parameter files are available on request.
