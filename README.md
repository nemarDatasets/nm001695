[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001695-blue)](https://doi.org/10.82901/nemar.nm001695)

# A large electroencephalographic motor imagery dataset for electroencephalographic brain computer interfaces

BIDS (`DatasetType`: `raw`, release `1.0.2`) subset conversion of the versioned Figshare collection **10.6084/m9.figshare.c.3917698.v1** (https://doi.org/10.6084/m9.figshare.c.3917698.v1, version `1`), associated with Kaya, Binli, Ozbay, Yanar, and Mishchenko (*Scientific Data*, 2018, https://doi.org/10.1038/sdata.2018.211).

- **SourceDatasets**: `https://doi.org/10.6084/m9.figshare.c.3917698.v1` (`DOI: "10.6084/m9.figshare.c.3917698.v1"`, `Version: "1"`).
- **License**: `CC0` (Creative Commons Zero `1.0` Universal / Public Domain Dedication, verified across all 77 items in the Figshare collection API).

## Collection Scope and Included Subset (`49` of `75` Experiments)

Querying the complete versioned Figshare collection (`https://api.figshare.com/v2/collections/3917698/articles?page_size=100`) returns **`77` total items**:
- **`75` EEG experiment articles** (`Experiment <PARADIGM>-Subject<A–M>-<YYMMDD>-...` across `13` upstream participants `SubjectA`–`SubjectM`), and
- **`2` non-EEG auxiliary items**: article `5579680` (*"Data acquisition Matlab scripts"*) and article `5554450` (*"Dataset description file."*).

This BIDS release publishes a verified subset of **`49` EEG recordings (`46.96 hours` / `169,063.53 s` total header-verified recording duration) from `12` participants** (`sub-A`, `sub-B`, `sub-C`, `sub-E`, `sub-F`, `sub-G`, `sub-H`, `sub-I`, `sub-J`, `sub-K`, `sub-L`, `sub-M`) across four paradigms:
- **`task-5f`** (`5F`, 5-finger motor imagery): `19` recordings (`6` at `200 Hz`, `13` high-frequency `HFREQ` sessions at `1000 Hz`) — all `19` upstream `5F` experiments are included.
- **`task-halt`** (`HaLT`, hand/leg/tongue 6-state motor imagery): `20` recordings (`200 Hz`) of `29` upstream `HaLT` experiments.
- **`task-nomt`** (`NoMT`, no-motor visual-cue baseline): `7` recordings (`200 Hz`) — all `7` upstream `NoMT` experiments are included.
- **`task-cla`** (`CLA`, classical left/right-hand 3-state motor imagery): `3` recordings (`200 Hz`, `sub-J` interactive sessions) of `17` upstream `CLA` experiments.

### Why `26` Experiments and `2` Non-EEG Items Were Left Out

1. **Non-EEG collection items (`2` items excluded)**: Figshare articles `5579680` (*"Data acquisition Matlab scripts"*) and `5554450` (*"Dataset description file."*) contain acquisition MATLAB code and collection documentation rather than EEG time series.
2. **Unstaged page-2 collection experiments (`26` of `75` experiments excluded)**: During initial staging, the Figshare Collection API was fetched with a single `50`-item page (`49` experiment articles plus `1` non-EEG script article `5579680`, which also caused an earlier README draft to misstate the collection size as `50` articles). The remaining `26` experiment articles listed on page 2 of collection `3917698.v1` were therefore not staged in this BIDS subset:
- **`CLA` (`14` excluded of `17` upstream `CLA` experiments)**: `5554504` (`SubjectA-160108`), `5554501` (`SubjectB-151019`), `5554507` (`SubjectB-151020`), `5554510` (`SubjectB-151215`), `5554519` (`SubjectC-151126`), `5554516` (`SubjectC-151216`), `5554513` (`SubjectC-151223`), `5554522` (`SubjectD-151125`), `5554525` (`SubjectE-151225`), `5554528` (`SubjectE-160119`), `5554534` (`SubjectE-160122`), `5554531` (`SubjectF-150916`), `5554540` (`SubjectF-150917`), `5554537` (`SubjectF-150928`) — includes the sole `SubjectD` experiment (`5554522`, *Experiment CLA-SubjectD-151125-3States*).
- **`HaLT` (`9` excluded of `29` upstream `HaLT` experiments)**: `5554555` (`SubjectA-160223`), `5554564` (`SubjectA-160308`), `5554561` (`SubjectA-160310`), `5554567` (`SubjectB-160218`), `5554558` (`SubjectB-160225`), `5554585` (`SubjectC-160224`), `5554582` (`SubjectC-160302`), `5554579` (`SubjectE-160219`), `5554588` (`SubjectE-160226`).
- **`FREEFORM` (`3` excluded of `3` upstream `FREEFORM` experiments)**: `5554546` (`SubjectB-151111`), `5554549` (`SubjectC-151208`), `5554552` (`SubjectC-151210`).

Because `SubjectD`'s single upstream session (`5554522`) is among those `26` unstaged `CLA` articles, this BIDS subset contains `12` participants (`sub-A`..`sub-M` excluding `sub-D`) rather than all `13` collection participants.

## Mapping of Figshare Source Articles to the `49` Included BIDS Recordings

Each included Figshare article has versioned DOI `10.6084/m9.figshare.<ArticleID>.v1` (`https://figshare.com/articles/dataset/<ArticleID>/1`):

| BIDS Recording (`*_eeg.vhdr`) | Figshare Article ID | Upstream Experiment Title | Rate (Hz) | Duration (s) |
|---|---|---|---:|---:|
| `sub-A/ses-160405/eeg/sub-A_ses-160405_task-5f_eeg.vhdr` | `6818672` | Experiment 5F-SubjectA-160405-5St-SGLHand | 200 | 3593.0 |
| `sub-A/ses-160408/eeg/sub-A_ses-160408_task-5f_eeg.vhdr` | `6818732` | Experiment 5F-SubjectA-160408-5St-SGLHand-HFREQ | 1000 | 3595.0 |
| `sub-B/ses-151110/eeg/sub-B_ses-151110_task-5f_eeg.vhdr` | `6818687` | Experiment 5F-SubjectB-151110-5St-SGLHand | 200 | 3623.0 |
| `sub-B/ses-160229/eeg/sub-B_ses-160229_task-halt_eeg.vhdr` | `5554573` | Experiment HaLT-SubjectB-160229-6States | 200 | 3318.0 |
| `sub-B/ses-160309/eeg/sub-B_ses-160309_task-5f_eeg.vhdr` | `6818771` | Experiment 5F-SubjectB-160309-5St-SGLHand-HFREQ | 1000 | 3582.0 |
| `sub-B/ses-160311/eeg/sub-B_ses-160311_task-5f_eeg.vhdr` | `6818777` | Experiment 5F-SubjectB-160311-5St-SGLHand-HFREQ | 1000 | 3596.0 |
| `sub-B/ses-160316/eeg/sub-B_ses-160316_task-5f_eeg.vhdr` | `6818681` | Experiment 5F-SubjectB-160316-5St-SGLHand | 200 | 3594.0 |
| `sub-C/ses-151204/eeg/sub-C_ses-151204_task-5f_eeg.vhdr` | `6818684` | Experiment 5F-SubjectC-151204-5St-SGLHand | 200 | 3611.0 |
| `sub-C/ses-160429/eeg/sub-C_ses-160429_task-5f_eeg.vhdr` | `6818774` | Experiment 5F-SubjectC-160429-5St-SGLHand-HFREQ | 1000 | 3582.0 |
| `sub-E/ses-160304/eeg/sub-E_ses-160304_task-halt_eeg.vhdr` | `5554597` | Experiment HaLT-SubjectE-160304-6States | 200 | 3323.0 |
| `sub-E/ses-160321/eeg/sub-E_ses-160321_task-5f_eeg.vhdr` | `6818765` | Experiment 5F-SubjectE-160321-5St-SGLHand-HFREQ | 1000 | 3585.0 |
| `sub-E/ses-160415/eeg/sub-E_ses-160415_task-5f_eeg.vhdr` | `6818741` | Experiment 5F-SubjectE-160415-5St-SGLHand-HFREQ | 1000 | 3587.0 |
| `sub-E/ses-160429/eeg/sub-E_ses-160429_task-5f_eeg.vhdr` | `6818744` | Experiment 5F-SubjectE-160429-5St-SGLHand-HFREQ | 1000 | 3671.0 |
| `sub-F/ses-151027/eeg/sub-F_ses-151027_task-5f_eeg.vhdr` | `6818678` | Experiment 5F-SubjectF-151027-5St-SGLHand | 200 | 3683.0 |
| `sub-F/ses-160202/eeg/sub-F_ses-160202_task-halt_eeg.vhdr` | `5554600` | Experiment HaLT-SubjectF-160202-6States | 200 | 3335.0 |
| `sub-F/ses-160203/eeg/sub-F_ses-160203_task-halt_eeg.vhdr` | `5554594` | Experiment HaLT-SubjectF-160203-6States | 200 | 3334.0 |
| `sub-F/ses-160204/eeg/sub-F_ses-160204_task-halt_eeg.vhdr` | `5554591` | Experiment HaLT-SubjectF-160204-6States | 200 | 3334.0 |
| `sub-F/ses-160209/eeg/sub-F_ses-160209_task-5f_eeg.vhdr` | `6818675` | Experiment 5F-SubjectF-160209-5St-SGLHand | 200 | 3592.0 |
| `sub-F/ses-160210/eeg/sub-F_ses-160210_task-5f_eeg.vhdr` | `6818780` | Experiment 5F-SubjectF-160210-5St-SGLHand-HFREQ | 1000 | 3590.0 |
| `sub-F/ses-160422/eeg/sub-F_ses-160422_task-nomt_eeg.vhdr` | `5554651` | Experiment NoMT-SubjectF-160422-0States | 200 | 3322.0 |
| `sub-G/ses-160301/eeg/sub-G_ses-160301_task-halt_eeg.vhdr` | `5554603` | Experiment HaLT-SubjectG-160301-6States | 200 | 3320.0 |
| `sub-G/ses-160322/eeg/sub-G_ses-160322_task-halt_eeg.vhdr` | `5554606` | Experiment HaLT-SubjectG-160322-6States | 200 | 3327.0 |
| `sub-G/ses-160412/eeg/sub-G_ses-160412_task-halt_eeg.vhdr` | `5554609` | Experiment HaLT-SubjectG-160412-6States | 200 | 3322.0 |
| `sub-G/ses-160413/eeg/sub-G_ses-160413_task-5f_eeg.vhdr` | `6818783` | Experiment 5F-SubjectG-160413-5St-SGLHand-HFREQ | 1000 | 3591.0 |
| `sub-G/ses-160428/eeg/sub-G_ses-160428_task-5f_eeg.vhdr` | `6818753` | Experiment 5F-SubjectG-160428-5St-SGLHand-HFREQ | 1000 | 3583.0 |
| `sub-H/ses-160628/eeg/sub-H_ses-160628_task-nomt_eeg.vhdr` | `5554648` | Experiment NoMT-SubjectH-160628-0States | 200 | 3323.0 |
| `sub-H/ses-160720/eeg/sub-H_ses-160720_task-halt_eeg.vhdr` | `5554618` | Experiment HaLT-SubjectH-160720-6States | 200 | 3322.0 |
| `sub-H/ses-160722/eeg/sub-H_ses-160722_task-halt_eeg.vhdr` | `5554612` | Experiment HaLT-SubjectH-160722-6States | 200 | 3337.0 |
| `sub-H/ses-160804/eeg/sub-H_ses-160804_task-5f_eeg.vhdr` | `6818789` | Experiment 5F-SubjectH-160804-5St-SGLHand-HFREQ | 1000 | 3582.0 |
| `sub-I/ses-160512/eeg/sub-I_ses-160512_task-nomt_eeg.vhdr` | `5554654` | Experiment NoMT-SubjectI-160512-0States | 200 | 3312.0 |
| `sub-I/ses-160609/eeg/sub-I_ses-160609_task-halt_eeg.vhdr` | `5554615` | Experiment HaLT-SubjectI-160609-6States | 200 | 3322.0 |
| `sub-I/ses-160628/eeg/sub-I_ses-160628_task-halt_eeg.vhdr` | `5554621` | Experiment HaLT-SubjectI-160628-6States | 200 | 3323.0 |
| `sub-I/ses-160719/eeg/sub-I_ses-160719_task-5f_eeg.vhdr` | `6818786` | Experiment 5F-SubjectI-160719-5St-SGLHand-HFREQ | 1000 | 4041.0 |
| `sub-I/ses-160723/eeg/sub-I_ses-160723_task-5f_eeg.vhdr` | `6818762` | Experiment 5F-SubjectI-160723-5St-SGLHand-HFREQ | 1000 | 3591.0 |
| `sub-J/ses-161026/eeg/sub-J_ses-161026_task-nomt_eeg.vhdr` | `5554657` | Experiment NoMT-SubjectJ-161026-0States | 200 | 3338.0 |
| `sub-J/ses-161121/eeg/sub-J_ses-161121_task-halt_eeg.vhdr` | `5554627` | Experiment HaLT-SubjectJ-161121-6States | 200 | 3388.0 |
| `sub-J/ses-170504/eeg/sub-J_ses-170504_task-cla_eeg.vhdr` | `6818792` | Experiment CLA-SubjectJ-170504-3St-LRHand-Inter | 200 | 3100.8 |
| `sub-J/ses-170508/eeg/sub-J_ses-170508_task-cla_eeg.vhdr` | `6818798` | Experiment CLA-SubjectJ-170508-3St-LRHand-Inter | 200 | 3109.5 |
| `sub-J/ses-170510/eeg/sub-J_ses-170510_task-cla_eeg.vhdr` | `6818795` | Experiment CLA-SubjectJ-170510-3St-LRHand-Inter | 200 | 3109.4 |
| `sub-K/ses-161025/eeg/sub-K_ses-161025_task-nomt_eeg.vhdr` | `5554660` | Experiment NoMT-SubjectK-161025-0States | 200 | 3672.0 |
| `sub-K/ses-161027/eeg/sub-K_ses-161027_task-halt_eeg.vhdr` | `5554624` | Experiment HaLT-SubjectK-161027-6States | 200 | 3556.0 |
| `sub-K/ses-161108/eeg/sub-K_ses-161108_task-halt_eeg.vhdr` | `5554633` | Experiment HaLT-SubjectK-161108-6States | 200 | 3330.0 |
| `sub-L/ses-161026/eeg/sub-L_ses-161026_task-nomt_eeg.vhdr` | `5554666` | Experiment NoMT-SubjectL-161026-0States | 200 | 3335.0 |
| `sub-L/ses-161116/eeg/sub-L_ses-161116_task-halt_eeg.vhdr` | `5554630` | Experiment HaLT-SubjectL-161116-6States | 200 | 3362.0 |
| `sub-L/ses-161205/eeg/sub-L_ses-161205_task-halt_eeg.vhdr` | `5554636` | Experiment HaLT-SubjectL-161205-6States | 200 | 3356.0 |
| `sub-M/ses-161108/eeg/sub-M_ses-161108_task-halt_eeg.vhdr` | `5554639` | Experiment HaLT-SubjectM-161108-6States | 200 | 3549.0 |
| `sub-M/ses-161116/eeg/sub-M_ses-161116_task-nomt_eeg.vhdr` | `5554663` | Experiment NoMT-SubjectM-161116-0States | 200 | 3392.0 |
| `sub-M/ses-161117/eeg/sub-M_ses-161117_task-halt_eeg.vhdr` | `5554645` | Experiment HaLT-SubjectM-161117-6States | 200 | 3327.0 |
| `sub-M/ses-161124/eeg/sub-M_ses-161124_task-halt_eeg.vhdr` | `5554642` | Experiment HaLT-SubjectM-161124-6States | 200 | 3393.0 |

## Modality, Channels, and Format

- **Format**: BrainVision (`.vhdr` / `.vmrk` / `.eeg`) converted from upstream MATLAB v5 (`.mat`) `o` structs via `MNE-Python 1.13.2` and `mne-bids 0.20.0`.
- **Channels**: `21` named 10–20 scalp/auricular EEG channels (`Fp1`, `Fp2`, `F3`, `F4`, `C3`, `C4`, `P3`, `P4`, `O1`, `O2`, `A1`, `A2`, `F7`, `F8`, `T3`, `T4`, `T5`, `T6`, `Fz`, `Cz`, `Pz`; `A1`/`A2` are earlobe reference channels) in `µV` (`binsuV == 1` upstream). An unnamed 22nd auxiliary column in the upstream MATLAB `data` array (`X3` synchronization channel not assigned an EEG electrode label) was excluded during conversion.
- **Sampling rates**: `200 Hz` (`36` standard recordings) and `1000 Hz` (`13` `5F-...-HFREQ` recordings).
- **Sessions**: BIDS `ses-<YYMMDD>` labels preserve the 6-digit session date token from each upstream experiment title (acquisition dates in headers are scrubbed for privacy hygiene).

## Paradigms and Event Labels

Events are extracted from the upstream `o.marker` vector (`0` = inter-trial background/rest) into `trial_type` in `*_events.tsv`:
- **`task-cla`** (`CLA`, 3-state motor imagery): `left-hand`, `right-hand`, `passive` / `feet` states per upstream marker convention.
- **`task-5f`** (`5F`, 5-finger motor imagery): `thumb`, `index`, `middle`, `ring`, `little`.
- **`task-halt`** (`HaLT`, 6-state motor imagery): `left-hand`, `right-hand`, `passive` / `hand`, `leg`, `tongue` states.
- **`task-nomt`** (`NoMT`, passive visual-cue baseline without motor imagery): visual cue markers recorded with zero motor imagery execution.

## Ethics and Citation

- **Ethics**: *"All experiments were approved by the Ethics Committees of Toros University and Mersin University in the city of Mersin, Turkey."* All participants gave written informed consent prior to the experiments, and participant identities were anonymized as `SubjectA`–`SubjectM` (Kaya et al., 2018, *Scientific Data*, `doi:10.1038/sdata.2018.211`, Methods).
- **How to cite**:
  - Kaya, M., Binli, M. K., Ozbay, E., Yanar, H., & Mishchenko, Y. (2018). A large electroencephalographic motor imagery dataset for electroencephalographic brain computer interfaces. *Scientific Data*, 5, 180211. https://doi.org/10.1038/sdata.2018.211
  - Mishchenko, Y., Kaya, M.,Ozbay, E., Yanar, H., & Binli, M. K. (2018). *A large electroencephalographic motor imagery dataset for electroencephalographic brain computer interfaces* (Version 1) [Collection]. Figshare. https://doi.org/10.6084/m9.figshare.c.3917698.v1
