[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001410-blue)](https://doi.org/10.82901/nemar.nm001410)

# Urai AE, Braun A, Donner THD. (2017) Pupil-linked arousal is driven by decision uncertainty and alters serial choice bias. Nature Communications, 8: 14637.

Source repository: https://doi.org/10.6084/m9.figshare.4300043.v8 (`doi:10.6084/m9.figshare.4300043.v8`, Version `8`, Licence: `CC-BY-4.0`).
Companion publication: Urai, A. E., Braun, A., & Donner, T. H. (2017), *Nature Communications* 8:14637 (`doi:10.1038/ncomms14637`, `PMC5337963`).

## Scope of This BIDS Conversion
- **Participants**: 27 healthy human observers (`sub-P01`..`sub-P27`).
- **Continuous Pupillometry & Gaze Time Series**: 1648 SR Research EyeLink 1000 blocks across sessions `ses-S01`..`ses-S07` totaling **206.2356 hours** (`beh/*_task-2ifc_run-*_recording-eyetrack_physio.tsv.gz` with horizontal/vertical gaze coordinates in `px` on the 1024x768 CRT display and pupil size in EyeLink camera units `a.u.`, decoded directly from upstream EyeLink `.edf` and `.asc` recordings with header sampling rates verified per block).
- **Behavioral Decisions**: Trial-level two-interval forced-choice (`task-2ifc`) motion discrimination tables (`beh/*_task-2ifc_beh.tsv`) converted from `2ifc_data_allsj.csv`.
- **Omitted Upstream Files**: Group-level MATLAB regression outputs (`GrandAverage.zip`, `MotionEnergy.zip`), stimulus dot-coordinate `.mat` logs (`Behav/*.mat`), and `dontuse_*` scratch folders remain at `doi:10.6084/m9.figshare.4300043.v8`. Local workstation paths and acquisition dates were scrubbed from EyeLink headers.

## Ethics
The ethics committee at the University of Amsterdam approved the study, and all observers gave their informed consent.
