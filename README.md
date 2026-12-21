# emg2speech: Preprocessed 31-Channel Facial and Neck Silent-Speech sEMG Subset

## Overview

This derivative dataset contains preprocessed 5000 Hz, 31-channel monopolar facial and neck surface electromyography (sEMG; Brain Vision actiCHamp Plus, Supervisc gel, right-earlobe reference electrode 32, left-earlobe ground) recorded during strictly silent speech articulation. It contains 1 subject (`sub-01`), 2 sessions (`ses-smallvocab` and `ses-largevocab`), 25 continuous 24-bit BDF recordings, 31 channels per recording, a 5000 Hz sampling frequency, and 9.2644 hours of recording time.

The dataset has one single healthy adult participant, represented only as the de-identified identifier `sub-01`. It comes from the public OSF project `emg2speech` (`https://osf.io/bgh7t/`, version `2025-07-29`, `CC-BY-4.0`; Gowda & Miller, `arXiv:2502.05762` / Findings of ACL 2026).

## Scope, Preprocessing, and Omissions

- **Converted**: Both silent-speech sEMG corpora uploaded to OSF `bgh7t`: `dataSmallVocab.npy` + `labelsSmallVocab.npy` (499 closed-vocabulary 9 s date/time utterances in `ses-smallvocab`, 5 runs) and `dataLargeVocab.pkl` + `labelsLargeVocab.pkl` (10,970 large-vocabulary sentences in `ses-largevocab`, 20 runs).
- **Omitted**: Synthesized/reference `.wav` audio directories (`/Audio/`, `/audioFIles/`), pretrained model checkpoints (`/ckptsLargeVocb/`, `/ckptsSmallVocab/`, `/ckptsNatoWords/`), and `/emg2qwerty/` checkpoints are omitted; this repository contains no audio or non-sEMG model artifacts.
- **Upstream preprocessing vs. conversion**: Upstream authors subtracted reference electrode 32, applied a 3rd-order Butterworth `80–1000 Hz` bandpass filter at `5000 Hz`, and segmented sentences at mouse-click boundaries. Conversion packaged the preprocessed `uV` arrays into 24-bit BDF runs without additional filtering or resampling.

## Identifier screening

Automated BDF identifier screening reached `annotations-budget` / `edf-headers-unread` on all 25 BDF recordings because they contain 11,469 sentence/utterance prompt annotations from the public OSF `bgh7t` corpus (`SmallVocab` + `LargeVocab` stimulus prompts). These prompts carry no participant names, dates, or personal identifiers. The only participant is the single healthy adult represented by the de-identified identifier `sub-01`.

## Directory layout

The curated repository layout is:

```text
LICENSE
README.md
CHANGES
.bidsignore
.gitattributes
.gitignore
dataset_description.json
participants.tsv
participants.json
channels.json
events.json
.github/
└── workflows/
    ├── bids-validation.yml
    ├── pr-merge.yml
    └── version-check.yml
.nemar/
└── metadata.json
derivatives/
└── neuralreport/
    ├── README.md
    ├── dataset_description.json
    ├── report.html
    └── summary.json
sub-01/
├── ses-smallvocab/
│   └── emg/        (5 recordings; each has .bdf, _emg.json, _channels.tsv, and _events.tsv)
└── ses-largevocab/
    └── emg/        (20 recordings; each has .bdf, _emg.json, _channels.tsv, and _events.tsv)
```

## Ethics and Source Attribution

- **Ethics**: Research was conducted in accordance with the principles embodied in the Declaration of Helsinki and in accordance with the University of California, Davis Institutional Review Board (IRB) Administration protocol 2078695-1. All participants provided written informed consent. All participants also provided consent for publication of deidentified data.
- **Upstream dataset**: https://osf.io/bgh7t/ (upstream title `emg2speech`, contributor Harshavardhana Gowda, `CC-BY-4.0`)
- **Companion paper**: https://arxiv.org/abs/2502.05762 (Harshavardhana T. Gowda & Lee M. Miller)

## Derivatives

`derivatives/neuralreport/` contains the automated quality-control summary (`report.html`, `summary.json`, `dataset_description.json`, and `README.md`). The report is self-contained with no external image assets.
