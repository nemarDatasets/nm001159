[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001159-blue)](https://doi.org/10.82901/nemar.nm001159)

# EEG microstate dynamics reveal trait-like differences in large-scale brain networks between ASMR responders and non-responders

Preprocessed (derivative) EEG, not raw recordings. This deposit converts the Zenodo record 17386373 to BIDS.

## Scope

- 20 participants (`sub-01` to `sub-20`), 75 recordings, 6.3 h.
- Every upstream file name carries the group code `Neg`; the record does not define it. The associated paper analyses 20 non-responders and 25 responders (49 recruited, 4 excluded), so these files appear to be the **non-responder group only**. No files of a second group are in the record, so the responder vs non-responder comparison in the title cannot be reproduced from this deposit.
- All 75 `.set` files of the record were converted. The record's analysis scripts (`.m`, `.Rmd`) are not included.

## Processing already applied by the source authors

Read from the EEGLAB history of the 75 source files and the associated paper:

- BioSemi ActiveTwo, 64 channels per recording, except `sub-02_task-negmctrlse`, which has 63 channels (`O2` is absent in the source file); the paper reports 2048 Hz acquisition and off-line down-sampling to 1024 Hz, while the deposited files are at 256 Hz.
- Re-referenced to the mastoid electrodes (EXG5, EXG6); band-pass 2-40 Hz (paper).
- Cut into 1 s epochs, linearly detrended, with epochs rejected (all files); ICA components removed and channels interpolated in many files.
- The remaining epochs are stored end to end as one signal, so each recording is **discontinuous** in time. The single `msEpoch` marker at the first sample is carried over from the source.

## Conditions (task labels, from upstream file names)

| task label | recordings | condition in the paper |
|---|---|---|
| `negtinglese` | 19 | ASMR Tingle: ASMR audio, report tingles |
| `negactrlse` | 18 | A Control: non-ASMR audio, report tingles |
| `negtctrlse` | 19 | S Control (report hand temperature); matched to `TCtrl` by elimination, the record does not define the code |
| `negmctrlse` | 19 | M Control: ASMR audio, press at absence of sensation |

One participant has two versions of the motor-control recording upstream. `acq-alt` is the file the source names with an underscore inside the participant code: a second processed version of the same condition (fewer epochs retained), not a second session. Do not count the two as independent data.

## Participants

Labels were assigned by this conversion. Some participants lack one or more conditions upstream. No demographics are provided per participant.

## Source

Villena-Gonzalez, Mario. "EEG microstate dynamics reveal trait-like differences in large-scale brain networks between ASMR responders and non-responders". https://doi.org/10.5281/zenodo.17386373 (CC-BY-4.0).
Associated publication: Alliende et al., Scientific Reports (2026), https://doi.org/10.1038/s41598-026-84435-w.

## Ethics

From the associated publication: "The protocol was approved by the Ethics Committee of Pontificia Universidad Católica de Chile (Protocol No. 190325015)." The paper also states that all participants gave written informed consent.

## Licence

CC-BY-4.0, as stated by the source record. See `LICENSE`.
