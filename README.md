<h1 align="center">Compute Head Positions from cHPI</h1>

<p align="center">
  Compute time-varying head positions from continuous head-position indicator (cHPI) signals in Elekta/MEGIN/Neuromag MEG data using MNE-Python.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.499"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.499-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Compute time-varying head positions from continuous head-position indicator (cHPI) signals in Elekta/MEGIN/Neuromag MEG data using MNE-Python.**

Computes time-varying head positions from the cHPI signals recorded with a continuous Elekta/MEGIN/Neuromag (or compatible) MEG recording ([see the MNE tutorial](https://mne.tools/stable/auto_tutorials/preprocessing/59_head_positions.html)). It extracts the cHPI coil amplitudes over time with [`mne.chpi.compute_chpi_amplitudes`](https://mne.tools/stable/generated/mne.chpi.compute_chpi_amplitudes.html), derives the time-varying coil locations with [`mne.chpi.compute_chpi_locs`](https://mne.tools/stable/generated/mne.chpi.compute_chpi_locs.html) and fits the head position over time with [`mne.chpi.compute_head_pos`](https://mne.tools/stable/generated/mne.chpi.compute_head_pos.html), then writes it to `headshape.pos` with `mne.chpi.write_head_pos`. Optional calibration, cross-talk, channels, events and destination files that are supplied are copied to the output directory unchanged, for use by downstream apps. A `product.json` records the processing status. Run it on raw MEG recordings that contain cHPI information, before bad-channel detection and Maxwell filtering.

| | |
|---|---|
| **Inputs** | `neuro/meg/fif` · `neuro/meg/fif-override` (optional) |
| **Outputs** | `neuro/meg/fif-override` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 1 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.499](https://doi.org/10.25663/brainlife.app.499) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `fif` | `neuro/meg/fif` | yes | Continuous MEG recording containing cHPI information. |
| `headshape` | `neuro/meg/fif-override` | no | Optional `headshape.pos` (registered input `Opt`). Not used to compute the head positions, which come from the cHPI coils; it is copied to `out_dir/headshape.pos` and then replaced there by the computed head positions. |
| `destination` | `neuro/meg/fif-override` | no | Optional destination transformation `.fif` file (e.g. computed by app-mean-transformation-matrix; registered input `Opt`). Not used by this app; copied to `out_dir/destination.fif` for downstream apps. |
| `calibration` | `neuro/meg/fif` | no | Optional fine-calibration file (`calibration_meg.dat`). Not mapped to an input of the registered App, so it is only available when set by hand in a local `config.json`. Not used by this app; copied to `out_dir`. |
| `crosstalk` | `neuro/meg/fif` | no | Optional cross-talk compensation file (`crosstalk_meg.fif`). Not mapped to an input of the registered App (local `config.json` only). Not used by this app; copied to `out_dir`. |
| `channels` | `neuro/meg/fif` | no | Optional BIDS `channels.tsv`. Not mapped to an input of the registered App (local `config.json` only). Not used by this app; copied to `out_dir/channels.tsv`. |
| `events` | `neuro/meg/fif` | no | Optional `events.tsv`. Not mapped to an input of the registered App (local `config.json` only). Not used by this app; copied to `out_dir/events.tsv`. |
| `destination_override` | `neuro/meg/fif-override` | no | Optional destination `.fif` file that overrides `destination`. Not mapped to an input of the registered App (local `config.json` only); copied to `out_dir/destination.fif`. |
| `headshape_override` | `neuro/meg/fif-override` | no | Optional `.pos` file that overrides `headshape`. Not mapped to an input of the registered App (local `config.json` only); copied to `out_dir/headshape.pos` and then replaced there by the computed head positions. |
| `channels_override` | `neuro/meg/fif-override` | no | Optional BIDS `channels.tsv` (e.g. computed by app-bad-channels) that overrides `channels`. Not mapped to an input of the registered App (local `config.json` only); copied to `out_dir/channels.tsv`. |
| `events_override` | `neuro/meg/fif-override` | no | Optional `events.tsv` that overrides `events`. Not mapped to an input of the registered App (local `config.json` only); copied to `out_dir/events.tsv`. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meg/fif-override` | `headshape.pos`: the time-varying head positions, readable with [`mne.chpi.read_head_pos`](https://mne.tools/stable/generated/mne.chpi.read_head_pos.html); plus unchanged copies of the optional input files that were supplied (`calibration_meg.dat`, `crosstalk_meg.fif`, `channels.tsv`, `events.tsv`, `destination.fif`). |

<details>
<summary><b>Parameters</b> (11)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `param_compute_amplitudes_t_step_min` | number | `required` | Minimum time step (s) to use to compute the cHPI amplitudes. Registered default: `0.01`. |
| `param_compute_amplitudes_t_window` | number | `required` | Time window (s) used to estimate the cHPI amplitudes. Registered default: `0.2`. |
| `param_compute_amplitudes_ext_order` | number | `required` | External order of the SSS-like interference suppression used to compute the cHPI amplitudes (integer). Registered default: `1`. |
| `param_compute_amplitudes_tmin` | number | `required` | Start time (s) of the recording to use to compute the cHPI amplitudes. Registered default: `0`. |
| `param_compute_amplitudes_tmax` | number | `required` | End time (s) of the recording to use to compute the cHPI amplitudes; blank or `null` uses the end of the recording. Registered default: `null`. |
| `param_compute_locs_t_step_max` | number | `required` | Maximum time step (s) to use to compute the HPI coil locations. Registered default: `1`. |
| `param_compute_locs_too_close` | enum | `required` | How to handle HPI positions that are too close to a sensor when computing the HPI coil locations. Options: `raise`, `warning`, `info`. Registered default: `raise`. |
| `param_compute_locs_adjust_dig` | boolean | `required` | If true, adjust the digitization locations used for fitting when computing the HPI coil locations. Registered default: `false`. |
| `param_compute_head_pos_dist_limit` | number | `required` | Minimum distance (m) to accept for the coil position fitting when computing the head positions. Registered default: `0.005`. |
| `param_compute_head_pos_gof_limit` | number | `required` | Minimum goodness of fit to accept for each coil when computing the head positions. Registered default: `0.98`. |
| `param_compute_head_pos_adjust_dig` | boolean | `required` | If true, adjust the digitization locations used for fitting when computing the head positions. Registered default: `false`. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.499](https://doi.org/10.25663/brainlife.app.499) (or search for "Compute headshape.pos file from cHPI recorded during MEG acquisition" in the Apps tab).
2. Select a `neuro/meg/fif` MEG recording with cHPI information as input (`fif`). Optionally add a `neuro/meg/fif-override` dataset (`headshape`, `destination`).
3. Set the parameters, or leave the registered defaults, and press **Execute**.
4. The head positions (`headshape.pos`, with the optional files that were supplied) are saved to the project as `neuro/meg/fif-override`. Use them in app-maxwell-filter for head-movement compensation, or in app-bad-channels for bad-channel detection.

### Locally

Requires Singularity/Apptainer, which `main` uses to run `brainlifemeeg/mne:1.12.1`.

1. Clone the App with its submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/head-pos.git
   cd head-pos
   ```

2. Create `config.json` with the input file and all the parameters (none has a default in the code, so every key must be present):

   ```json
   {
       "fif": "/path/to/sub-01_task-example_raw.fif",
       "param_compute_amplitudes_t_step_min": 0.01,
       "param_compute_amplitudes_t_window": 0.2,
       "param_compute_amplitudes_ext_order": 1,
       "param_compute_amplitudes_tmin": 0,
       "param_compute_amplitudes_tmax": null,
       "param_compute_locs_t_step_max": 1,
       "param_compute_locs_too_close": "raise",
       "param_compute_locs_adjust_dig": false,
       "param_compute_head_pos_dist_limit": 0.005,
       "param_compute_head_pos_gof_limit": 0.98,
       "param_compute_head_pos_adjust_dig": false
   }
   ```

3. Run the App:

   ```bash
   ./main
   ```

   `out_dir/headshape.pos` and `product.json` are written in the working directory.

## Configuration Parameters

The input files (`fif`, `headshape`, `destination`, `calibration`, `crosstalk`, `channels`, `events` and the `*_override` files) are listed under Inputs above. The code has no built-in default for any of the keys below: each is read from `config.json` without a fallback, so a key that is missing stops the App with an uncaught `KeyError` (only `fif` is checked up front and reported in `product.json`). On brainlife.io the registered App fills every key in with the value given as "Registered default" in the table. A blank value in `config.json` is read as `null` and passed to MNE as `None`: for `param_compute_amplitudes_tmax` this means the end of the recording and for the two `adjust_dig` keys it behaves like `false`, but for the other parameters there is no fallback to a default (a blank `param_compute_amplitudes_tmin`, `param_compute_amplitudes_t_window` or `param_compute_locs_too_close` is rejected by MNE, and a blank `param_compute_amplitudes_t_step_min` is read by `numpy.arange` as a 1 s step).

| key | type | default | description |
|---|---|---|---|
| `param_compute_amplitudes_t_step_min` | number | `required` | Minimum time step (s) to use to compute the cHPI amplitudes. Registered default: `0.01`. |
| `param_compute_amplitudes_t_window` | number | `required` | Time window (s) used to estimate the cHPI amplitudes. Registered default: `0.2`. |
| `param_compute_amplitudes_ext_order` | number | `required` | External order of the SSS-like interference suppression used to compute the cHPI amplitudes (integer). Registered default: `1`. |
| `param_compute_amplitudes_tmin` | number | `required` | Start time (s) of the recording to use to compute the cHPI amplitudes. Registered default: `0`. |
| `param_compute_amplitudes_tmax` | number | `required` | End time (s) of the recording to use to compute the cHPI amplitudes; blank or `null` uses the end of the recording. Registered default: `null`. |
| `param_compute_locs_t_step_max` | number | `required` | Maximum time step (s) to use to compute the HPI coil locations. Registered default: `1`. |
| `param_compute_locs_too_close` | enum | `required` | How to handle HPI positions that are too close to a sensor when computing the HPI coil locations. Options: `raise`, `warning`, `info`. Registered default: `raise`. |
| `param_compute_locs_adjust_dig` | boolean | `required` | If true, adjust the digitization locations used for fitting when computing the HPI coil locations. Registered default: `false`. |
| `param_compute_head_pos_dist_limit` | number | `required` | Minimum distance (m) to accept for the coil position fitting when computing the head positions. Registered default: `0.005`. |
| `param_compute_head_pos_gof_limit` | number | `required` | Minimum goodness of fit to accept for each coil when computing the head positions. Registered default: `0.98`. |
| `param_compute_head_pos_adjust_dig` | boolean | `required` | If true, adjust the digitization locations used for fitting when computing the head positions. Registered default: `false`. |

## Technical Details

- The recording is opened with `allow_maxshield=True`, so data that were acquired in MaxShield mode (and not yet Maxwell-filtered) are accepted.
- The head positions are computed from the cHPI coils, not from the `headshape` input: a `headshape` or `headshape_override` file that is supplied is copied to `out_dir/headshape.pos` and then overwritten there by the computed head positions.
- Missing optional files (a path that does not exist) are skipped silently; a `*_override` file that does not exist falls back to the file it overrides.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Compute Head Positions from cHPI. brainlife.io App. [doi:10.25663/brainlife.app.499](https://doi.org/10.25663/brainlife.app.499)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Aurore Bussalb (https://github.com/abussalb)
- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
