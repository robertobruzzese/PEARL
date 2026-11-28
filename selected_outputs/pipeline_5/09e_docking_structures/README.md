# PEARL Pipeline 5 — EGFR Docking Coordinates

## Overview

This directory contains selected three-dimensional docking
coordinates generated during Pipeline 5, step 09e
(DiffDock Docking and Pose Interaction Evaluation).

The structures are provided for visualization and
reproducibility of the EGFR–small-molecule docking results.

## Files

| File | Description |
|---|---|
| `09e_receptor_chain_B.pdb` | EGFR receptor structure used in the 09e docking workflow. |
| `MOL00053_selected_rank3.sdf` | Selected DiffDock pose of MOL00053 (pose rank 3). |
| `MOL00484_selected_rank4.sdf` | Selected DiffDock pose of MOL00484 (pose rank 4). |

All three files are unmodified copies of the original
Pipeline 09e outputs.

## Scientific interpretation

The ligand coordinates are expressed in a coordinate
system geometrically compatible with the supplied
EGFR receptor structure.

MOL00053 and MOL00484 were included in the
chemically filtered candidate shortlist evaluated
using DiffDock.

Subsequent site-specific analyses distinguished
the two selected poses:

- MOL00053: classified as off-site relative to
  the native EGF–EGFR interaction interface.
- MOL00484: retained structural site relevance
  to the native EGF–EGFR interface.

These classifications refer to the evaluated
configurations and should not be interpreted as
experimental evidence of binding or inhibition.

The presence of a docking pose does not establish
binding affinity, biological activity, or interference
with EGF–EGFR signaling.

## Visualization

The receptor PDB and each ligand SDF can be loaded
together in molecular visualization software such as
PyMOL or UCSF ChimeraX.

For example, to visualize MOL00484 in PyMOL:

    load 09e_receptor_chain_B.pdb, EGFR
    load MOL00484_selected_rank4.sdf, MOL00484
    show cartoon, EGFR
    show sticks, MOL00484
    color cyan, EGFR
    color yellow, MOL00484
    zoom MOL00484, 12

MOL00053 can be visualized analogously by loading
its corresponding SDF file.

## MOL00570

MOL00570 was identified during pharmacophore-based
screening in step 09c.

A three-dimensional pharmacophore-aligned conformer
is available in the original 09c outputs. However,
this conformer is not a validated EGFR docking pose.

MOL00570 was not included in the original
chemically filtered DiffDock shortlist used in 09e.

Accordingly, no MOL00570 docking coordinates are
included in this directory.

## Provenance

Pipeline: PEARL — Pipeline 5

Step: 09e — DiffDock Docking and Pose Interaction Evaluation

Original output locations:

- `pipeline_5_pharmacophore_09e_diffdock/inputs/09e_receptor_chain_B.pdb`
- `pipeline_5_pharmacophore_09e_diffdock/structures/MOL00053_selected_rank3.sdf`
- `pipeline_5_pharmacophore_09e_diffdock/structures/MOL00484_selected_rank4.sdf`

The original receptor and ligand coordinates have
been preserved without modification.
