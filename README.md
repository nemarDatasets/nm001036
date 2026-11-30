[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001036-blue)](https://doi.org/10.82901/nemar.nm001036)

# RAW Deep Brain Stmulation Recordings

## What this dataset is

Intra-operative microelectrode recordings (MER) acquired during 46 deep brain stimulation surgeries for Parkinson's disease. The Mendeley record describes 4650 recordings with patient, surgery, hemisphere, electrode name, recording depth, length and a class label (1 = recorded within the subthalamic nucleus, 0 otherwise). Here each run holds the trajectories recorded simultaneously at one depth (up to a few channels), 24 kHz, about 10 s each; `ses-left` / `ses-right` are the hemispheres. The dataset title is spelled as on the source record.

## Source and license

- Source record: https://data.mendeley.com/datasets/tr93krswn2 (doi:10.17632/tr93krswn2)
- License on the source record: CC BY-NC 3.0 (DataCite `cc-by-nc-3.0`); this copy carries the same license.
- Paper: https://doi.org/10.1016/j.neunet.2023.11.021
- A sibling release by the same authors (doi:10.17632/h9tbvgjgjv, 83 surgeries, STN/SNr) is NEMAR nm000486.

## Conversion for NEMAR

The release's `npz` rows were written to BrainVision; trailing zero padding beyond the release's `length` field was dropped. No filtering, re-referencing or resampling was applied.

## Known limitations

- Sample values in the release do not exceed +/-250; samples at that bound are probably saturated. The source record does not describe the amplifier range or any clipping step.
- Amplitudes are labelled uV as in the release's example code; the record text itself does not state the unit.
- Electrode coordinates and the recording reference are not provided by the source (`n/a`).

## Ethics

> All medical data were gathered with the written permission of the bioethics committee. Informed consent was obtained from all subjects before undergoing the DBS procedure.

Source of this statement: Ciecierski & Mandat 2023, doi:10.1016/j.neunet.2023.11.021 (publisher full text; not re-checked on 2026-11-28 because the article is not openly readable).

## How to cite

Cite the Mendeley Data release: Ciecierski K. RAW Deep Brain Stmulation Recordings. Mendeley Data, doi:10.17632/tr93krswn2 (CC BY-NC 3.0), and Ciecierski & Mandat, Neural Networks 2023, doi:10.1016/j.neunet.2023.11.021.

## Overlap with NEMAR nm000486
1,618 of the 4,650 recordings in this release (34.8%) are sample-identical to recordings of the authors' sibling release doi:10.17632/h9tbvgjgjv, hosted as NEMAR nm000486. They include 1,438 of the 1,440 recordings labelled class 1 (recorded within the subthalamic nucleus). Every patient of this release has some overlapping recordings (16% to 51% per patient). Measured on 2026-11-28 by comparing the first 4,096 samples of every recording of both releases; 150 matched pairs were also compared over their full length and were identical. Do not pool the two datasets without removing these recordings.
