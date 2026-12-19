[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001513-blue)](https://doi.org/10.82901/nemar.nm001513)

# Local Field Potential (LFP) data recorded from externalized Essential Tremor DBS Patients during 3 upper-limb movement tasks

## What this dataset is

BIDS (derivative) iEEG dataset: Local Field Potential (LFP) data recorded from externalized Essential Tremor DBS Patients during 3 upper-limb movement tasks. This deposit contains 8 participant(s); 40 iEEG recording(s); task(s): pegboard, posture, pouring. Source record: https://data.mrc.ox.ac.uk/lfp-et-dbs.
Local field potentials (LFPs) recorded from the bilateral thalamic DBS leads (targeting the ventral intermediate nucleus (VIM)
and/or zona incerta (ZI)) of 8 patients with essential tremor, recorded while the leads were externalised a few days
after implantation. Patients performed a pegboard insertion task, a posture hold with the arms stretched out in front, and a
rice-pouring task between two cups, with DBS on and off.

THIS IS A DERIVATIVE DATASET: the release only contains the authors' processed signals. The LFP was high-pass filtered
(4th-order one-pass Butterworth, 1 Hz cut-off) at 2048 Hz, and each file carries a per-sample movement label that the authors
derived from EMG and accelerometer data (the EMG/accelerometer signals themselves are not in the release).


## Citation and contact

Rodriguez, F., He, S., Tan, H.. "Local Field Potential (LFP) data recorded from externalized Essential Tremor DBS Patients during 3 upper-limb movement tasks". https://data.mrc.ox.ac.uk/lfp-et-dbs. This deposit is a preserving BIDS structure BIDS conversion of that release.

## Source
- Dataset: Rodriguez F, He S, Tan H. "Local Field Potential (LFP) data recorded from externalized Essential Tremor DBS
  Patients during 3 upper-limb movement tasks". University of Oxford (MRC Brain Network Dynamics Unit), 2022.
  doi:10.5287/bodleian:ZVNyvrw7R; https://data.mrc.ox.ac.uk/lfp-et-dbs. Licence: Creative Commons Attribution-ShareAlike 4.0 International
  (CC BY-SA 4.0), as stated on the record page, on the download form and in the README inside the zip. This
  repackaging is distributed under the same licence.
- First published in: He S, Baig F, Mostofi A, Pogosyan A, Debarros J, Green AL, Aziz TZ, Pereira EA, Brown P, Tan H.
  Closed-Loop Deep Brain Stimulation for Essential Tremor Based on Thalamic Local Field Potentials. Mov Disord.
  2021;36(4):863-873. doi:10.1002/mds.28513 (PMC7610625).
- Code that loads this release: https://github.com/fer-rplazas/feature-extraction-methods
- Funding: Medical Research Council, UKRI (MR/P012272/1, MC_UU_12024/1, MC_UU_00003/2); S. He: BRAIN Non-Clinical
  Post-Doctoral Fellowship.

## Contents
- 8 patients (`sub-ET<k>` = release folder ET<k>), 40 continuous recordings, 5.56 h in total,
  5 to 13 min each. Recordings per task: task-pegboard: 10, task-posture: 16, task-pouring: 14
  (ET5, ET6 and ET8 have no pegboard recording; ET3 has no pouring recording).
- `task-<pegboard|posture|pouring>_acq-dbs<off|on>`: task and DBS condition from the release file name `<Task>_<on|off>.h5`.
- Channels `LFP1..LFPn`: the rows of the release `LFP` array, type DBS, values unchanged (float32). The release does not
  give channel names, units, the contact pair or the hemisphere of each row; units are therefore `n/a`. The amplitudes
  (standard deviation of a few to tens of units) look like microvolts, but the release does not say so. The number of rows
  can differ between the off and on files of a patient. Some on-stimulation files have rows with much larger variance
  (for example ET2 rows 4-5, all ET7/ET8 on rows), presumably stimulation artefact; they are kept as released and marked
  `good` because the release does not flag them.
- `events.tsv`: the release `label` array written as consecutive runs of equal value (`label_1` / `label_0`, with the
  first sample); this reproduces the array exactly.

## Recording (from He et al. 2021, the publication the release refers to)
- Bipolar LFPs from two adjacent contacts or two contacts neighbouring the stimulation contact, recorded in differential
  bipolar mode with a TMSi Porti amplifier at 2048 Hz (first-order low-pass at 4.8 kHz, digital sinc3 filter at 553 Hz).
  For the directional leads the segmented levels were joined into ring contacts.
- Leads: Abbott Infinity 1.5 mm directional leads (ET1-ET7) and a Boston Scientific linear 8-contact lead (ET8).
- Stimulation (on condition): monopolar, 130 Hz, 60 us biphasic pulses, 1-3 V; unilateral (left) for ET1 and
  unilateral (right) for ET2.

## Localisation
No per-channel coordinates or contact labels are in the release, so `electrodes.tsv` lists LFP1..LFPn with x, y, z = n/a
and the stated target (VIM/ZI). He et al. 2021 Table 1 gives, per patient and hemisphere, the ACPC coordinates (mm) of the
most dorsal (top: contact 4, contact 5 for ET8) and most ventral (bottom: contact 1) contacts; they are copied as printed
(x is the unsigned lateral distance) into `participants.tsv` (`acpc_top_bottom_contacts_mm`) and each subject's
`coordsystem.json`. They are not assigned to channels.

## Participants
Sex and age are from He et al. 2021 Table 1, whose patient numbers ET1-ET8 match the release folders (the release refers
to that paper for the patients' clinical details).

## Overlap with other datasets
He et al. 2025 (Brain 148(6):2093-2107) report that a subset of participants from He et al. 2021 are also included in their separate clinical release ("Bilateral recordings of EEGs, LFPs, and tremor in people with essential tremor under DBS-OFF and DBS-ON conditions", doi:10.60964/bndu-kshc-a492), which contains raw multi-channel posture-task recordings. Because posture-task LFP recordings overlap between the two releases (1 Hz high-pass filtered LFP here versus raw multi-channel recordings there), researchers should not count the two releases as independent cohorts or pool overlapping posture recordings without accounting for duplicate participants and recordings. The pegboard and pouring tasks are unique to this release. No participant-level crosswalk is provided here.

## Privacy
The release contains no names, dates or hospital identifiers (HDF5 files carry no attributes; patients are ET1-ET8).

## Ethics

The study was approved by the local ethics committee and all patients gave informed written consent before the experiment.

Source (verbatim, Methods): He S et al. (2021), Closed-loop deep brain stimulation for essential tremor based on thalamic local field potentials, Mov Disord 36(4):863-873, doi:10.1002/mds.28513 (PMC7610625; the paper cited by the source README.txt as First Published In).

## Reading channels with units n/a in MNE-Python (added 17 Oct 2026)

Channels whose unit is `n/a` (in channels.tsv and in the BrainVision headers) hold the source values unchanged; their physical unit is not stated by the source (see above). `mne_bids.read_raw_bids` / `mne.io.read_raw_brainvision` read them with scale 1, so MNE reports the stored numbers as volts (a value of 20 appears as 20 V, i.e. 2e7 µV). Treat these numbers as source units, not volts. Measured on 17 Oct 2026 (1 Hz high-pass, 60 s, 8 subjects): DBS robust SD 2.9-223 units (range too wide to assign µV).

## Units (updated 18 Oct 2026)


## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-SA-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The study was approved by the local ethics committee and all patients gave informed written consent before the experiment..

## At a glance

- 8 participant(s); task(s): pegboard, posture, pouring (conversion is preserving BIDS structure; details in Conversion below).

## Conversion

Converted to BIDS iEEG (`DatasetType`: `derivative`) using Authors' processing, b3w12_convert_ett.py preserving BIDS structure. Sidecar sampling frequency: 2048.0 Hz.
