[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001440-blue)](https://doi.org/10.82901/nemar.nm001440)

# emg2speech (Gowda et al., 2025)

This derivative contains preprocessed facial and neck surface EMG recorded while a participant silently articulated dates and sentences. It covers the SmallVocab and LargeVocab arrays only. The four NATO-word participant folders, both audio directories, three checkpoint directories and the emg2qwerty directory are excluded.

## Source

Harshavardhana Gowda, *emg2speech*, OSF, https://osf.io/bgh7t (DOI [10.17605/osf.io/bgh7t](https://doi.org/10.17605/osf.io/bgh7t)). OSF lists Harshavardhana Gowda as the only contributor, so Gowda is the only dataset author here. The author-year in the title refers to the associated 2025 paper by Gowda and Miller. The data are distributed under CC-BY-4.0 (see LICENSE).

The DOI identifies the OSF project, which has no registered release or file checksums. The files are held in the project's Box storage, so this table identifies the converted versions by size and by the modification time that OSF reports (checked 2026-12-26):

| File | Bytes | Last modified (UTC) |
| --- | ---: | --- |
| `dataSmallVocab.npy` | 5,568,840,128 | 2025-07-29 22:30:24 |
| `labelsSmallVocab.npy` | 400,128 | 2025-07-29 22:14:06 |
| `dataLargeVocab.pkl` | 35,774,917,094 | 2025-07-29 23:14:24 |
| `labelsLargeVocab.pkl` | 392,503 | 2025-07-29 22:13:58 |

The [authors' repository](https://github.com/HarshavardhanaTG/emg2speech) lists the source files. Gowda and Miller describe the protocol in [Non-invasive electromyographic speech neuroprosthesis: a geometric perspective](https://arxiv.org/abs/2502.05762), sections 4.1, 5 and C.1.

## Sessions and events

The two session labels identify corpora. Both use `sub-01` because the paper says the study "is demonstrated on a single healthy participant" and reports several individuals only for the NATO-word data, which are not included here. The paper describes one participant for each corpus but does not explicitly link the two, so analyses that depend on a shared identity should treat the sessions separately. The task label `silentspeech` means articulation without audible speech. Run numbers follow successive blocks of trials in each source array. The 25 BDF files concatenate discontinuous trials. Each has an EMG sidecar, a channel table and an event table.

| Session | Source data and labels | Runs | Trials | Train / validation / test |
| --- | --- | ---: | ---: | ---: |
| `ses-smallvocab` | `dataSmallVocab.npy`, `labelsSmallVocab.npy` | 5 | 499 | 370 / 30 / 99 |
| `ses-largevocab` | `dataLargeVocab.pkl`, `labelsLargeVocab.pkl` | 20 | 10,970 | 8,000 / 1,000 / 1,970 |

The paper describes 500 SmallVocab trials. The signal array contains 499, so the conversion pairs these with the first 499 labels. The authors' `smallVocabManifold.ipynb` and `smallVocabEuclidean.ipynb` notebooks use the same pairing (`labelsSmallVocab.npy[:499]`) and the same 370 / 30 / 99 split. The release does not explain the missing trial. Each `silent_date_time` trial spans nine seconds for weekday, month, day and year. Each `silent_sentence` trial covers one variable-length English sentence.

The 11,469 rows in the event tables give run-relative timing, condition, corpus index, word count and split. The tables omit prompt text. For trial analysis, use the event durations because LargeVocab files extend to the next whole second after the last trial.

## Acquisition and conversion

The researchers recorded 31 monopolar EMG channels at 5000 Hz with an actiCHamp Plus amplifier. They used the left earlobe for ground, subtracted the right-earlobe reference (electrode 32) and applied a third-order Butterworth bandpass filter from 80 to 1000 Hz. The source arrays are not z-normalized. The authors' notebooks apply per-channel, per-trial z-normalization after loading them, and the signals here keep different amplitudes across channels.

The source does not state the amplitude unit, so the channel tables give `units` as `n/a`. The numeric values were stored in 24-bit BDF at 5000 Hz without rescaling to a physical unit, filtering or resampling. The BDF headers contain the text `uV`, which the converter wrote and the source does not confirm. Software such as MNE-Python reads that text and multiplies the values by 1e-6. Treat amplitudes as relative. The files span 33,352 seconds (9.2644 hours) including run-end padding. The quality report is in `derivatives/neuralreport/report.html`.

## Ethics

Gowda and Miller state in section 8 of the paper:

> Research was conducted in accordance with the principles embodied in the Declaration of Helsinki and in accordance with the University of California, Davis Institutional Review Board (IRB) Administration protocol 2078695-1. All participants provided written informed consent. All participants also provided consent for publication of deidentified data.
