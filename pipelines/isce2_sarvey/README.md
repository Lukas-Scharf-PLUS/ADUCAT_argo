# isce2-sarvey pipeline (Argo)

Download → ISCE2 coregistration with ESD (radar coordinates) → MiaplPy load → SARvey
point time series → point file. The code of each step lives in its own repository and
runs from its published image:

| Step | Repository | Image |
| --- | --- | --- |
| Download SLCs and orbits | `SLC_downloader` | `ghcr.io/lukas-scharf-plus/slc_downloader` |
| ISCE2 topsStack | `isce2-dolphin-minpty` (GitHub: `isce2-dolphin-mintpy`), only its `isce` step | `ghcr.io/lukas-scharf-plus/isce2-dolphin-mintpy` |
| MiaplPy load, SARvey, export | `isce2-sarvey` (GitHub: `sarvey_pipeline`) | `ghcr.io/lukas-scharf-plus/sarvey_pipeline` |

The sarvey_pipeline image has no ISCE2, so the ISCE2 step uses the isce2-dolphin-mintpy
image. That gives the same kind of ISCE2 stack as the isce2-dolphin-mintpy pipeline (same
ISCE2 settings and DEM), so SARvey and dolphin points can be compared directly.

## Files

```
pipelines/isce2_sarvey/
├── workflow.yaml             download -> isce -> load -> sarvey -> export
├── configs/
│   └── ASC_073/
│       ├── isce.yaml         isce2-dolphin-mintpy config, used only for its isce step
│       └── sarvey.yaml       isce2-sarvey config (AOI, SARvey options)
└── README.md
```

## How the pipeline works

`workflow.yaml` runs six steps one after another:

```
download-slc -> download-orbits -> isce -> load -> sarvey -> export
```

| Step | Image and command | What it does |
| --- | --- | --- |
| `download-slc`, `download-orbits` | slc_downloader | as in the isce2-dolphin-mintpy pipeline |
| `isce` | isce2-dolphin-mintpy: `run isce.yaml --steps isce` | DEM conversion and cut, swath selection, ISCE2 topsStack (NESD) of the bursts covering the AOI. No crop, dolphin or MintPy |
| `load` | sarvey_pipeline: `run sarvey.yaml --steps load` | crops the ISCE2 stack to the SARvey AOI with MiaplPy: `inputs/slcStack.h5`, `inputs/geometryRadar.h5` |
| `sarvey` | sarvey_pipeline: `run sarvey.yaml --steps sarvey` | SARvey steps 0-4 (`sarvey_steps`): interferogram network, first-order points, unwrapping, APS filtering, densification |
| `export` | sarvey_pipeline: `run sarvey.yaml --steps export` | the final points as GeoPackage (`sarvey_export`) and Parquet, copied to `/work/final` |

All steps share one volume, mounted at `/work`:

```
/work/
├── input/
│   ├── slc/S1_073_ASC/   .SAFE folders            (download-slc)
│   ├── orbits/           .EOF files               (download-orbits)
│   ├── dem/              dem.tif                  (input artifact, isce step)
│   └── config/           isce.yaml                (input artifact, isce step)
│                         sarvey.yaml              (input artifact, load, sarvey and export steps)
├── processed/            paths.work_dir of isce.yaml
│   ├── isce/             ISCE2 topsStack           (not uploaded, ~2 GB per date here)
│   ├── logs/             ISCE2 logs, versions.json -> output artifact
│   ├── pipeline_config.yaml                       -> output artifact (processed/isce_config.yaml)
│   └── sarvey/<sarvey_aoi_name>/                  paths.work_dir of sarvey.yaml
│       ├── inputs/       slcStack.h5, geometryRadar.h5, crop_window.json -> output artifact
│       ├── isce_links/   symlinks into the ISCE2 stack (not uploaded)
│       ├── logs/         miaplpy_load.log          -> output artifact
│       └── <sarvey_run_name>/  config.json, outputs/ (all SARvey files and figures), logs/ -> output artifact
├── final/
│   ├── S1_ASC_073_VV_<first>_<last>_<sarvey_aoi_name>_sarvey_<sarvey_run_name>.parquet -> output artifact
│   └── p2_coh<XX>_ts.gpkg  (name from SARvey's final time series file, XX = 100 × coherence_p2)
├── tmp/                  TMPDIR of the SARvey steps
└── logs/                 argo_<step>.log, peaks, storage_report.txt/.json -> output artifact
```

**Inputs** are files in the artifact bucket. Their keys are the workflow parameters
`dem_key`, `isce_config_key` and `sarvey_config_key`. The default DEM is the one of the
ISCE2 stack of the SARvey server runs (`vienna_bevdsm_cop30_ellipsoid_10m.tif`). The DEM
is always loaded as `dem/dem.tif`, so another DEM only needs another `dem_key` (and the
matching `dem_vertical_datum` in `isce.yaml`). There is no water mask: SARvey selects its
points by temporal phase coherence.

**Outputs** are uploaded unpacked to `<s3_output_prefix>/<workflow name>/processed/...`
and `.../final/`. The SLCs, orbits and the ISCE2 stack are not uploaded. Uploaded are the
cropped stack `inputs/` (~2.4 GB for the Vienna centre and 2019-2026) and the whole
SARvey run folder, including `outputs/ifg_stack.h5` (every interferogram, ~7 GB). With
both, SARvey can be run again elsewhere (other options, `--steps sarvey export`) without
ISCE2.

**Logs.** Each step tees its console output to `/work/logs/argo_<step>.log`; the exit
handler uploads all of `/work/logs` to `<s3_output_prefix>/<workflow name>/logs/`, so the
logs stay readable after the workflow is deleted. The detailed logs: ISCE2 in
`processed/logs/` (one log per ISCE2 command in `isce/`), MiaplPy in
`processed/sarvey/<aoi>/logs/miaplpy_load.log`, SARvey and the export in
`processed/sarvey/<aoi>/<run>/logs/` (`pipeline.log`, `sarvey_console.log`, SARvey's own
logs and `versions.json`).

**Storage report.** The exit handler writes the disk use of every input and processed
folder (the subfolders of `processed/isce` and the SARvey AOI and run folders) and the
peak volume usage of the `isce`, `load` and `sarvey` steps to
`<s3_output_prefix>/<workflow name>/logs/storage_report.txt` (and `.json`).

## How to run it

### One-time setup

1. The three images must be published on ghcr.io (see the isce2-dolphin-mintpy README;
   the sarvey_pipeline image is built by the `sarvey_pipeline` repository on a push to
   `main`). Make the packages public, or give the cluster pull access.
2. Upload both configs to the bucket, at the keys of `isce_config_key` and
   `sarvey_config_key`:

   ```bash
   mkdir -p ~/bucket/WP5_Infrastructure_and_Underground_Safety/argo_configs/isce2_sarvey
   cp -r pipelines/isce2_sarvey/configs/ASC_073 \
     ~/bucket/WP5_Infrastructure_and_Underground_Safety/argo_configs/isce2_sarvey/
   ```

   Upload them again after every change. The workflow reads the bucket copies.
3. The Kubernetes secret `cdse`, as for the isce2-dolphin-mintpy pipeline (`S3_KEY`,
   `S3_SECRET`, and for `slc_mode=bursts` also `USERNAME` and `PASSWORD`). No `cds`
   secret is needed: SARvey estimates the atmosphere from the data (APS filtering), not
   from ERA5.

### Submit

Default run: ascending track 73, 2019-01-01 ... 2026-11-01, Vienna city centre.

```bash
argo lint pipelines/isce2_sarvey/workflow.yaml
argo submit pipelines/isce2_sarvey/workflow.yaml --watch
```

Other dates: `-p start_date=2025-01-01 -p end_date=2025-03-01`. A short test (a few
dates) is enough to check the chain; SARvey needs at least a few dozen dates for
meaningful results.

The parameters `platforms`, `slc_mode`, `slc_max_threads`, `slc_max_retries` and
`slc_second_pass` work as in the isce2-dolphin-mintpy pipeline (see its README).
Specific to this pipeline:

- `slc_bbox`: the SARvey AOI plus its 50 m buffer, rounded outwards
  (`16.33 48.17 16.41 48.23`, WEST SOUTH EAST NORTH).
- `sarvey_aoi_name` and `sarvey_run_name` must match `paths.work_dir`
  (`/work/processed/sarvey/<sarvey_aoi_name>`) and `run_name` in `sarvey.yaml`. Argo needs
  the upload paths before the steps run, so they are given twice. The `load` step checks
  that they match and otherwise stops at once with exit code 2 and a message.
- `isce_image`, `sarvey_image`: pin `sha-<commit>` tags for reproducible runs.

## Configuration notes

- **AOI.** Default: the city-centre infrastructure box of the dolphin sweeps
  (`[48.178, 48.225, 16.335, 16.405]`, ~27 km², about 470 x 1659 radar pixels), the main
  AOI of the SARvey server runs (`sarvey_S1_073_ASC_centre.yaml`). The same box is in
  three places: `aoi.bbox` of `isce.yaml` (ISCE2 processes only the bursts overlapping it,
  here bursts 1 and 2 of IW1, a third of the 6 bursts of all of Vienna), `aoi.bbox` of
  `sarvey.yaml` (the crop) and `slc_bbox` of the workflow (the download). Change all three
  together. For a larger AOI, see "Memory of SARvey" below: all of Vienna does not fit.
- **SARvey options** are those of the server config `sarvey_S1_073_ASC_centre.yaml`
  (first parametrisation, reasons in `sarvey.yaml`), with `num_cores: 15`. The `sarvey`
  section of `sarvey.yaml` takes every option of SARvey's `config.json`. The pipeline
  checks them against SARvey's defaults when the load step starts (after ISCE2), before it
  loads anything: a typo then fails within seconds; upload the fixed file and RETRY.
- **Resources.** `isce` and `sarvey` use the settings of the big steps of the
  isce2-dolphin-mintpy pipeline: CPU limit 15 and request 14, memory 40 GiB (request =
  limit). `isce.num_proc × isce.omp_threads` = 5 × 3 and `sarvey.general.num_cores` = 15
  match the 15 CPUs. `load` (MiaplPy reads and writes one date at a time) and `export` get
  2-4 CPUs and 16 GiB. If a pod stays Pending with "Insufficient cpu" or "Insufficient
  memory", see the isce2-dolphin-mintpy README, "Resources".
- **Memory of SARvey.** Step 0 writes `ifg_stack.h5` with every interferogram of every AOI
  pixel and holds one patch of it in memory (`sarvey.general.num_patches`). For the Vienna
  centre and 2019-2026 (~380 dates, ~1100 interferograms with `num_ifgs: 3`) that is
  ~7 GB, so 1 patch fits the 40 GiB. Steps 3 and 4 are not split into patches: they hold
  the interferogram phases of all second-order points at once (step 3 used ~2 GB for
  84,000 points x 620 interferograms on the server test AOI). The number of points grows
  with the AOI and with lower `coherence_p2` (test AOI: 14 % of the pixels at 0.8, 36 %
  at 0.6). All of Vienna (~18 million pixels, ~1100 interferograms, roughly 2 million
  points at 0.8) would need far more than 40 GiB in steps 3-4. SARvey is meant for areas
  of a few km (the paper's largest S1 area is 6 x 4.5 km); for more of Vienna, run several
  AOIs of about this size.
- **Volume size.** Scaled from the full-Vienna ISCE2 stack (6.5 GB per date for 6 bursts,
  see the isce2-dolphin-mintpy README): for the centre's 2 bursts about 2.2 GB ISCE2 and
  0.3 GB bursts per date (8 GB for a date that falls back to the complete product), plus
  ~10 GB SARvey: about 1 TB for 2019-01 ... 2026-11. `storage: 2500Gi` leaves room for
  fallbacks. Check the storage report of the first run and adjust.
- **Clean-up and resuming** as in the isce2-dolphin-mintpy pipeline: after a failure the
  workflow and its volume are kept for 3 days, and **RETRY** continues on the same volume
  (not RESUBMIT, which starts on an empty one). ISCE2 skips finished run files, and the
  load step reuses `inputs/` if it holds the stack's current dates. The sarvey step always
  runs `sarvey_steps` from the start. The `load`, `sarvey` and `export` steps load
  `sarvey.yaml` from the bucket when they start: after a config error, upload the
  corrected file and RETRY; ISCE2 is not repeated.
- **Images** default to `latest` with `imagePullPolicy: Always`. The SARvey run records the
  image's commit and the package versions in `<run>/logs/versions.json`.
