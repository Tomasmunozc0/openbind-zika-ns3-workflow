# OpenBind Blind Challenge 1: structure prediction workflow (Zika NS2B-NS3 protease)

## Introduction

OpenBind Blind Challenge 1 asks participants to predict the bound structure of 400 small molecules
(from fragments to lead-like compounds) against the Zika virus NS2B-NS3 protease, in the closed, active
conformation (PDB 29HN). Our submission covers 322 lead-like compounds and 78 fragments.
The approach combines knowledge from public structures, solvent-mapping simulations, restrained docking,
and a physics-based stability filter (Dynamic Undocking) to choose between docking poses.

This repository is informative only. It describes the workflow in general terms and contains no
challenge data, structures or results.

## Workflow

### 1. Target and structure survey
All public NS2B-NS3 protease entries of the Zika polyprotein were collected and classified by
NS2B/NS3 conformation (closed, active form versus open forms). Only closed-state structures were
used as receptors, since the challenge construct is closed.

### 2. Ligand analysis
- The ligands of the public structures (about 190 real ligands, artefacts excluded) were clustered with a
  consensus of three fingerprints (ECFP4, Atom Pair, Topological Torsion), because no single
  fingerprint was reliable on its own (ECFP4 separates close analogues that differ by one ring atom).
  Spectral clustering on a sparsified similarity graph was used as a complementary view.
- The 400 query compounds were compared with these ligands, to see which have a known analogue
  and how coverage depends on the similarity threshold.
- Fragments (MW < 250) were linked to their parent compounds in the public structures, which
  defined a separate route for the fragment set.

### 3. MDMix hot spots
Mixed-solvent MD of the apo protein with three probe mixtures (ethanol-water, an amide-based mixture and a
pyridine-based one), three replicas each, gave density and free-energy maps for hydrophobic, polar,
donor, acceptor and water probes. Hot spots were clustered into pockets and ranked by
estimated affinity. This defined the docking cavity and the pharmacophore restraints
(mandatory donor and aromatic features, optional acceptor).

### 4. Ligand preparation
Compounds were protonated at the crystallisation pH (4.8) with LigPrep/Epik, with tautomers and
up to 5 conformers each. Stereochemistry was kept as given in the input SMILES, and 3D
coordinates were regenerated where the prepared structure was flat.

### 5. Docking (rDock)
Four closed-state receptors (7h1t, 7h2c, 7i9o, 7ia4) were protonated with MOE, superposed, and
docked with a restrained protocol: 20 runs per conformer, with the best 5 poses per compound and receptor
kept by interaction score. A conserved water was kept as explicit solvent where present.

**Validation.** Known crystal ligands were cross-docked on the same receptors as a positive control.
The top-ranked pose was within 2 Å of the crystal pose in about 14 of 24 pairs, and a correct pose
was among the sampled ones in about 20 of 24. The ranking is therefore the weaker part of the protocol,
which motivated an extra filter.

### 6. Pose selection with Dynamic Undocking
Poses were kept if the ligand contacts the Gly151 backbone carbonyl (an N or O partner within 3.5 Å) and
are not duplicates. For each of these poses (about 3,200 in all), OpenDUck measured the work needed to
break that contact (WQB): low values mean a labile contact, high values a stable one. Settings: chunked
receptor, gaff2/amber14/TIP3P, 0.1 M salt, HMR, 10 SMD cycles at 300 K and 325 K.
The pose with the highest minimum WQB was chosen per compound.

**Outcome.** For the lead-like compounds, most best poses were stable (about 86% above 6 kcal/mol),
a minority medium (about 12%, 3 to 6), and very few labile (about 2%). A small number of
compounds without a suitable contact pose were submitted with their docking pose only.

### 7. Assembly and checks
Chosen complexes were superposed on the reference structure by NS3 C-alpha atoms and written as
protein plus ligand PDB files. Ligand connectivity was checked against the expected SMILES,
structures were checked with PoseBusters, and poses with close protein contacts were refined with a short
restrained minimisation. Fragment complexes followed their own route, based on the parent crystal ligands.

## Tools
rDock, OpenDUck, Amber/AmberTools, MDMix, Schrödinger LigPrep/Epik, MOE, RDKit, PoseBusters, Python.
Jobs ran on an HPC cluster (CPU and GPU nodes).

Scripts and parameter files are available on request.
