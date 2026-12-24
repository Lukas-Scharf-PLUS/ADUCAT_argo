# aducat_argo

Argo Workflows for the ADUCAT InSAR processing chains, and the config files they
use. Each pipeline has its own folder with its workflow, its configs and a README.
The code of every step lives in its own repository and runs from its published
Docker image. This repository contains no Python code, only YAML.

| Pipeline | Steps | Folder |
| --- | --- | --- |
| compass-dolphin | download → COMPASS (geocoded GSLCs) → dolphin → point file | [`pipelines/compass_dolphin`](pipelines/compass_dolphin/README.md) |
| isce2-dolphin-mintpy | download → ISCE2 (radar coordinates, ESD) → dolphin → MintPy → point file | [`pipelines/isce2_dolphin_mintpy`](pipelines/isce2_dolphin_mintpy/README.md) |
| isce2-sarvey | download → ISCE2 (radar coordinates, ESD) → MiaplPy load → SARvey → point file | [`pipelines/isce2_sarvey`](pipelines/isce2_sarvey/README.md) |
| snap-stamps | download (burst zips) → SNAP (ESD, StaMPS export) → StaMPS PS selection → pystamps → point file [→ EGMS comparison] | [`pipelines/snap_stamps`](pipelines/snap_stamps/README.md) |

The pipelines share the downloader and write point files with the same metadata
layout, so their results can be compared directly. isce2-sarvey runs its ISCE2 step
with the isce2-dolphin-mintpy image and the same ISCE2 settings. snap-stamps is the
classic persistent scatterer chain (single reference date, no MATLAB) of the
PSI_pipeline repository, for all of Vienna.

## Project structure

```
aducat_argo/
├── pipelines/
│   ├── compass_dolphin/
│   │   ├── workflow.yaml          the Argo workflow
│   │   ├── configs/ASC_073/       compass.yaml, dolphin.yaml
│   │   └── README.md
│   ├── isce2_dolphin_mintpy/
│   │   ├── workflow.yaml          the Argo workflow
│   │   ├── configs/<track>/       pipeline.yaml for ASC_073, ASC_146, DES_022, DES_124
│   │   └── README.md
│   ├── isce2_sarvey/
│   │   ├── workflow.yaml          the Argo workflow
│   │   ├── configs/ASC_073/       isce.yaml, sarvey.yaml
│   │   └── README.md
│   └── snap_stamps/
│       ├── workflow.yaml          the Argo workflow
│       ├── configs/ASC_073/       psi.yaml
│       └── README.md
├── tools/
│   └── memory_probe.yaml          finds the largest memory request that fits on the node
└── README.md
```

Add a new pipeline as another folder under `pipelines/`, and a new track or area as
another folder under its `configs/`, for example `configs/DES_124/`.

## Configs in the bucket

The workflows read their configs from the artifact bucket, not from this repository.
The bucket mirrors this layout:

```
WP5_Infrastructure_and_Underground_Safety/argo_configs/<pipeline>/<track>/<file>
```

For example `argo_configs/isce2_dolphin_mintpy/ASC_073/pipeline.yaml`. Upload a
config again after every change, as described in each pipeline's README.

## Tools

`tools/memory_probe.yaml` is a small workflow for when a big step stays Pending with
"Insufficient memory". It tries pods with the CPU of a big step and 46, 44, ... 24 GiB
of memory, one after another, and its `summary` step prints the largest size that
starts on the node. Nothing is written to the bucket. Terminate Pending workflows
before running it.

## Common setup

- The images must be published on ghcr.io. Each repository's GitHub workflow does
  this on a push to `main`.
- The cluster needs the Kubernetes secret `cdse` with the keys `S3_KEY` and
  `S3_SECRET`, the CDSE S3 credentials used by the download steps. The burst
  download (`slc_mode=bursts`, the default of the isce2-dolphin-mintpy pipeline and
  always used by snap-stamps) also needs the keys `USERNAME` and `PASSWORD`: the
  email address and password you use to log in at dataspace.copernicus.eu. The burst
  service accepts only a login token of that account, not the S3 keys or
  `CLIENT_ID`/`CLIENT_SECRET`. The downloader cannot enter a two-factor code, so use
  an account without two-factor authentication. Without these two keys, use
  `slc_mode=full` (not possible for snap-stamps, which reads burst zips).
- All images run as the non-root user `mambauser` (UID/GID 57439). The workflows'
  `securityContext` with `fsGroup: 57439` makes the shared volume writable.
- Successful workflows are deleted after 5 minutes (`ttlStrategy`). Failed ones are
  deleted after 2 hours (compass-dolphin) or kept with their volume for 3 days
  (isce2-dolphin-mintpy, isce2-sarvey, snap-stamps), so they can be resumed with
  RETRY. The uploaded outputs stay in the bucket.
