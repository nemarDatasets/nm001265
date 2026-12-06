[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001265-blue)](https://doi.org/10.82901/nemar.nm001265)

# Data for "The error-related negativity and error-related temporal binding: Different predictors of task performance?"

## Overview
This BIDS dataset contains raw continuous scalp EEG recordings from 37 human participants (19.56 hours total, 37 recordings) collected at McMaster University for Jenkins & Obhi (2026), *The error-related negativity and error-related temporal binding: Different predictors of task performance?* (*Neuropsychologia*, 221, 109334, https://doi.org/10.1016/j.neuropsychologia.2025.109334).

## Source and Scope
- **Upstream record:** Harvard Dataverse `doi:10.7910/DVN/EG2KJJ` (Version 1.0, https://doi.org/10.7910/DVN/EG2KJJ), deposited by Michael Jenkins under CC0-1.0.
- **Scope:** All 37 raw Neuroscan Curry `.cnt` recordings in Version 1.0 of the Dataverse deposit were converted to lossless float32 BrainVision format (`.vhdr`/`.vmrk`/`.eeg`). As stated on Dataverse and in Section 2.1 of the article, the 37 recruited undergraduate participants include 7 who were excluded during later data processing (30 retained in final published analyses). Original `.cnt`/`.dap`/`.rs3` files and 37 standalone behavioral `.csv`/`.tab` files are omitted from this BIDS release tree and remain linked via the upstream DOI.

## Experimental Design and Recording
- **Task (`task-flanker`):** Modified Eriksen Flanker task (vertical array of seven white angle brackets `<` or `>`, 360 trials in 10 blocks of 36 trials, half congruent and half incongruent) paired with action-outcome temporal interval estimation (200, 500, or 800 ms delays before colored feedback circle).
- **Hardware and Channels:** Recorded continuously at 1000 Hz using a 64-channel Neuroscan Quik-Cap with 36 EEG channels (34 scalp channels `FP1`–`O2` plus `M1` and `M2` mastoids), 1 horizontal EOG channel (`HEO`), and 1 hardware `Trigger` channel (38 channels total), online reference near `Cz`, impedances `< 15 kΩ`, and no online filters applied (Jenkins & Obhi, 2026, Section 2.2.2).
- **Events:** Trigger markers were extracted directly from each Neuroscan `.cnt` event table (32 distinct numeric codes across the dataset) and stored in `*_events.tsv` with `trial_type` formatted as `trigger_<code>`. Raw numeric codes are preserved unchanged without invented condition mappings.

## Conversion and Privacy
- Converted from Neuroscan Version 3.0 32-bit `.cnt` files to BIDS 1.10.0 BrainVision float32 format without filtering, downsampling, or re-referencing, applying per-channel Neuroscan calibration (`(raw - baseline) * sensitivity * calib / 204.8` in microvolts, converted to Volts).
- Recording dates and times were cleared (`meas_date` omitted, BrainVision `New Segment` timestamps cleared) for privacy compliance.

## Ethics
All participants provided written informed consent prior to participation, and the study was approved by the McMaster Research Ethics Board.

## License
CC0-1.0 (Public Domain Dedication), matching Harvard Dataverse `doi:10.7910/DVN/EG2KJJ` Version 1.0.
