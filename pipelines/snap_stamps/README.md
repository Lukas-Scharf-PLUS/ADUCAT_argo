# snap-stamps pipeline (Argo)

Download → SNAP (coregistration with ESD, interferograms, StaMPS export) → StaMPS PS
selection (`mt_prep_snap`) → pystamps (StaMPS steps 1-8) → PS point file, optionally
compared with EGMS. The classic persistent scatterer (PS) chain, without MATLAB. The code
of each step lives in its own repository and runs from its published image:

| Step | Repository | Image |
| --- | --- | --- |
| Download burst zips and orbits | `SLC_downloader` | `ghcr.io/lukas-scharf-plus/slc_downloader` |
| SNAP, prep, stamps, export, compare | `PSI_pipeline` (local folder `SNAP-StaMPS`) | `ghcr.io/lukas-scharf-plus/psi_pipeline` |

The PSI_pipeline image contains ESA SNAP 14, the conda environment of the whole-Vienna
run (from the lock files of the repository) and the StaMPS C++ tools. Its GitHub workflow
builds it on every push to `main` (see the PSI_pipeline README, "Docker image").

The download uses the SLC_downloader of the other pipelines, not the phidown download of
the PSI_pipeline repository: it retries failed bursts, falls back to complete products,
replaces them in a second pass and keeps the CDSE burst zips (`--keep_burst_zips`). These
zips are exactly the input the PSI pipeline reads; it assembles them into SAFEs itself.

## Files

```
pipelines/snap_stamps/
├── workflow.yaml             check-inputs -> download -> snap -> prep -> stamps -> export [-> compare]
├── configs/
│   └── ASC_073/
│       └── psi.yaml          PSI_pipeline config: whole Vienna, track 73, IW1 + IW2
└── README.md
```

## How the pipeline works

`workflow.yaml` runs these steps one after another:

```
check-inputs -> download-slc -> download-orbits -> snap -> prep -> stamps -> export [-> compare]
```

| Step | Image and command | What it does |
| --- | --- | --- |
| `check-inputs` | psi_pipeline | loads `psi.yaml` and the DEM, checks the config with the pipeline's own check, the paths, track and swaths against the workflow parameters, that the DEM and `slc_bbox` cover the buffered AOI, and that SNAP and the StaMPS tools are in the image. Stops within a minute with exit code 2 and a list of the problems, before hours of downloading |
| `download-slc` | slc_downloader: `--mode bursts --keep_burst_zips` | burst zips of IW1 + IW2 for every date, plus a second pass for dates that fell back to complete products (`slc_second_pass`) |
| `download-orbits` | slc_downloader | precise orbit files for every date |
| `snap` | psi_pipeline: `run psi.yaml --steps snap` | per date, 4 at a time: burst zips → SAFE (phidown), split + orbits, Back-Geocoding + ESD on the reference date, interferogram, topographic phase, swath merge, subset to the AOI, StaMPS export (SNAP via sarpyx) |
| `prep` | `--steps prep` | StaMPS `mt_prep_snap`: PS candidates per patch (amplitude dispersion) |
| `stamps` | `--steps stamps [--resume]` | pystamps, StaMPS steps 1-8: steps 1-4 per patch, steps 5-8 in 4 parts along range (`pystamps.merge_parts`) |
| `export` | `--steps export` | PS points with velocity, time series, height correction and position: `results/ps_points.parquet` (the parts joined) |
| `compare` | `--steps compare` | velocity comparison with EGMS (`results/egms_comparison.*`); only if `egms_key` is set |

All steps share one volume, mounted at `/work`:

```
/work/
├── input/
│   ├── slc/S1_073_ASC/
│   │   ├── burst_zips/   CDSE burst zips, the input of the snap step       (download-slc)
│   │   ├── *.SAFE        burst SAFEs of the downloader, only for the orbit download
│   │   └── inventory/    acquisitions.csv: bursts, fallbacks, failures per date
│   ├── orbits/           .EOF files                                         (download-orbits)
│   ├── dem/dem.tif       input artifact (dem_key)
│   ├── config/psi.yaml   input artifact (psi_config_key), loaded again by every PSI step
│   └── egms/egms.parquet input artifact of the compare step (egms_key)
├── processed/psi/        paths.work_dir of psi.yaml
│   ├── stack.csv         dates, bursts, reference                           -> output artifact
│   ├── pipeline_config.yaml  the config as used                             -> output artifact
│   ├── logs/             pipeline.log, storage.csv, versions.json, mt_prep_snap and pystamps logs -> output artifact
│   ├── snap/             reference, dates/<date>/ (snap.log, done marker), DEM copy  (not uploaded)
│   ├── stamps/           StaMPS folder: exported images, PATCH_*, parts/    (parms.mat, parts.json uploaded)
│   ├── pystamps_home/    pystamps cache                                     (not uploaded)
│   └── results/          ps_points.parquet, EGMS comparison                 -> output artifact
├── tmp/                  TMPDIR of the PSI steps
└── logs/                 argo_<step>.log, resources_<step>.tsv, logs of failed SNAP dates, storage_report.txt/.json -> output artifact
```

**Inputs** are files in the artifact bucket. Their keys are the workflow parameters
`dem_key`, `psi_config_key` and `egms_key`. The default DEM is the 10 m BEV DSM /
Copernicus GLO-30 of the ISCE2 pipelines (`vienna_bevdsm_cop30_ellipsoid_10m.tif`,
ellipsoid heights). The whole-Vienna run of PSI_pipeline used the 5 m version
(`..._5m.tif`, 3.5 GB): upload it and set `dem_key` to reproduce that run exactly. The
DEM is always loaded as `dem/dem.tif`; its height datum must match
`paths.dem_vertical_datum` in `psi.yaml`. No water mask is needed: PS are selected by
their amplitude and phase stability.

**Outputs** are uploaded unpacked to `<s3_output_prefix>/<workflow name>/processed/psi/...`
and `.../logs/`. The SLCs, orbits, SNAP products and the StaMPS folder are not uploaded
(~100 GB for 2020-2024). The result is `results/ps_points.parquet` (GeoParquet, one row
per PS: position, height, coherence, velocity, and the LOS displacement per date as one
column per date). The PSI_pipeline README ("Looking at the results in the InSAR viewer")
shows how to open it.

**Logs.** Each step appends its console output to `/work/logs/argo_<step>.log`, so a
retry keeps the earlier output. The exit handler uploads all of `/work/logs` to
`<s3_output_prefix>/<workflow name>/logs/`, so the logs stay readable after the workflow
is deleted. The detailed logs of the pipeline are in `processed/psi/logs/`
(`pipeline.log`, `mt_prep_snap.log`, `pystamps.log`, `versions.json` with the image's
commit and every tool version). The SNAP log of every date that did not finish is copied
to `logs/snap_failed_dates/<date>.log`.

**Storage and resource report.** The exit handler writes the disk use of the inputs (with
the number of burst zips and SAFE folders) and of every folder of `processed/psi` (with the
subfolders of `snap/` and `stamps/`, the StaMPS patches summed) to
`<s3_output_prefix>/<workflow name>/logs/storage_report.txt` (and `.json`). For each PSI
step (`snap`, `prep`, `stamps`, `export`, `compare`) it adds the running time, the peak
volume usage, the peak memory of the container (of its processes, the number an OOMKill
counts, and with the page cache) and the CPUs used (CPU time / time: the mean, and the
most in 9 of 10 minutes). These come from `logs/resources_<step>.tsv`, one line per minute
written by the step's wrapper from the container's cgroup (volume used, memory, CPU time
so far). A step that uses 4 of its 15 CPUs shows up there at once. The pipeline's own
`processed/psi/logs/storage.csv` records the run folder before and after every step.

## How to run it

### One-time setup

1. **Image.** Push PSI_pipeline to `main`: its GitHub workflow builds
   `ghcr.io/lukas-scharf-plus/psi_pipeline` (estimated half an hour: SNAP download and
   install, conda environment, StaMPS build, the test suite). The first build is also the
   first test of the Dockerfile: check the build log in the repository's Actions tab. Then make the package **public**
   (GitHub → Packages → psi_pipeline → Package settings → Change visibility), as the
   other images: the workflow pulls without a secret.
2. **Config.** Upload `psi.yaml` to the bucket, at the key of `psi_config_key`:

   ```bash
   mkdir -p ~/bucket/WP5_Infrastructure_and_Underground_Safety/argo_configs/snap_stamps
   cp -r pipelines/snap_stamps/configs/ASC_073 \
     ~/bucket/WP5_Infrastructure_and_Underground_Safety/argo_configs/snap_stamps/
   ```

   Upload it again after every change. The workflow reads the bucket copy.
3. **Secret.** The Kubernetes secret `cdse` with `S3_KEY`, `S3_SECRET` and, because this
   pipeline always downloads bursts, `USERNAME` and `PASSWORD` (see the main README,
   "Common setup"). No `cds` secret: StaMPS filters the atmosphere from the data.
4. **Optional:** the EGMS points as Parquet (e.g. EGMS L2A 073 2020-2024, as used by
   PSI_pipeline's `compare` step) and the 5 m DEM, uploaded to the bucket.

### Submit

Default run: ascending track 73, 2020-01-01 ... 2024-12-31, all of Vienna (IW1 + IW2).

```bash
argo lint pipelines/snap_stamps/workflow.yaml
argo submit pipelines/snap_stamps/workflow.yaml --watch
```

Other dates: `-p start_date=2019-01-01 -p end_date=2026-11-30`. With EGMS:
`-p egms_key=WP5_Infrastructure_and_Underground_Safety/<path>/egms_073_2020_2024.parquet`
(and `comparison.velocity_column` in `psi.yaml` for that period).

Parameters:

- `orbit_state`, `relative_orbit`, `platforms`, `slc_max_threads`, `slc_max_retries`,
  `slc_second_pass`: as in the isce2-dolphin-mintpy pipeline (see its README).
  `relative_orbit` and `orbit_state` name the burst folder
  (`/work/input/slc/S1_<orbit>_<ASC|DES>/burst_zips`), which must be `paths.burst_dir` of
  `psi.yaml`: check-inputs compares them.
- `slc_bbox` (WEST SOUTH EAST NORTH) must cover `aoi.bbox` of `psi.yaml` plus
  `aoi.buffer_m`; `slc_swaths` must contain `stack.swaths`. Both are checked.
- `slc_second_pass` is `"true"`: the PSI pipeline reads only burst zips, so a date that
  stays a complete product is skipped (logged as "burst(s) missing").
- `stamps_resume` (`"true"`): the stamps step keeps finished pystamps steps and patches on
  a RETRY. Set `"false"` only to recompute after changing StaMPS parameters of a step that
  already ran.
- `downloader_image`, `psi_image`: pin `sha-<commit>` tags for reproducible runs.

### First runs

1. **Smoke test**, 5 dates: `-p start_date=2020-01-01 -p end_date=2020-01-31`. Checks the
   image (SNAP, StaMPS, pystamps on the cluster) and the whole chain in 1-2 hours.
   With 5 dates the PS selection means little (PSI_pipeline README, "Whole Vienna",
   smoke test: 70 % of all pixels pass). The resource part of the storage report shows
   what SNAP needs per date, which does not depend on the number of dates.
2. **2020-2024** (the default), with `egms_key`: compare with the whole-Vienna run of
   PSI_pipeline (784,378 PS, EGMS RMSE 0.54 mm/yr with the 5 m DEM).
3. **Longer periods**, e.g. `-p start_date=2019-01-04 -p end_date=2026-04-29` (~345
   dates, the period of the isce2_dolphin_mintpy configs): see "Up to ~350 dates" below.

## Configuration notes

- **AOI.** `aoi.bbox` of `psi.yaml` is the bounding box of the Vienna city boundary
  (~30 × 23 km, as in the other pipelines), plus 200 m. It lies in IW1 (west, ~76 %) and
  IW2 (east) of track 73; bursts 154935 and 154936 of both swaths cover it
  (`stack.burst_ids`). The downloader fetches 3 bursts per swath for `slc_bbox`; the
  snap step uses the 2 configured ones. Another AOI needs other `burst_ids` (they must
  be consecutive) and possibly other `swaths`: change `psi.yaml` and `slc_bbox`
  together; check-inputs stops if they do not fit.
- **Processing settings** are those of the whole-Vienna run of PSI_pipeline
  (`config/vienna_asc073_2020_2024_whole.yaml`; reasons in the comments of `psi.yaml`).
  Changed for the cloud: the paths, the SNAP and pystamps resources, 10 × 8 patches
  instead of 8 × 5 (see "Patches and memory"), and the exported
  images are kept after `prep` (`stamps.delete_images_after_prep: false`, ~60 GB for
  2020-2024), so `prep` can be repeated without SNAP. All options: PSI_pipeline
  `config/example.yaml`.
- **Resources.** `snap` and `stamps` use the settings of the big steps of the other
  pipelines: CPU request 14, limit 15, memory 40 GiB (request = limit; the most the
  usera node allows, see the main README, `tools/memory_probe.yaml`). SNAP runs 4 dates
  at a time with 4 threads and a 6 GB heap each (`snap.parallel_pairs`, `threads`,
  `memory`): ~28.5 GB (7.1 GB per date measured in the first cloud run, where 3 dates × 5
  threads used only 9.4 of the 15 CPUs on average). pystamps uses the pod's CPU limit of
  15 (`pystamps.cpu_workers: 0`; the pod sees the node's 16 CPUs). `prep` is single-threaded C++/csh
  (4 CPUs, 16 GiB), `export` 4 CPUs and 32 GiB (peak ~10 GB for 207 dates, growing with
  the dates). If a pod stays Pending with "Insufficient cpu/memory", see the
  isce2-dolphin-mintpy README, "Resources".
- **Patches and memory.** StaMPS splits the AOI into `range_patches × azimuth_patches`
  patches (10 × 8) for `prep` and pystamps steps 1-4. Steps 1-3 run one patch per CPU at
  once (`pystamps.parallel_patches: 0`; steps 1-2 as one pystamps process per patch,
  because pystamps itself runs them one patch after the other at ~1 CPU: PSI_pipeline
  README, known issue 16), steps 4-8 one patch at a time with all 15 CPUs as threads. Steps 5-8 join all patches, which did not fit in memory for all of
  Vienna, so `pystamps.merge_parts` (4) runs them in 4 parts along range, and `export`
  joins the parts (aligned on their shared PS). pystamps limits its own memory
  (`pystamps.memory_limit_gb: 34` of the pod's 40 GiB, split between the patches running
  at once), so a patch that needs more stops inside pystamps instead of the pod being
  OOMKilled. The stamps step then continues the unfinished patches by itself with half as
  many at once (twice the memory each), down to one, and then with half as many threads
  (step 4 needs memory per thread); the log says so ("stopped at the memory limit ...
  continuing"). Only if one patch with one thread does not fit does it stop with an error
  that names the settings to change: then change `psi.yaml` (more patches before `prep`,
  more `merge_parts`), upload it and RETRY; with `stamps_resume` the finished patches are
  kept. More patches only take effect if `prep` runs again. 10 × 8 instead of the 8 × 5 of
  the whole-Vienna run: its largest patch (148 thousand candidates) took 79 min of step 3
  on one core with 207 dates, longer than all other patches together on 15 CPUs. The
  patches overlap by 50 pixels, so 10 × 8 computes ~14 % more candidates, and the PS can
  differ slightly from that run (StaMPS selects per patch). This `psi.yaml` needs a
  psi_pipeline image from 2026-12-28 on: older images reject `parallel_patches: 0`
  (check-inputs stops within a minute).
- **Failed SNAP dates.** A date that fails does not stop the others: the snap step fails
  after all dates, retries up to twice by itself, and a RETRY processes only the dates
  without a `done` marker. The SNAP log of each failed date is in `logs/snap_failed_dates/`. A date
  that keeps failing (e.g. a damaged burst) can be left out with `stack.exclude_dates`.
  Leaving out the first or last date moves the middle of the period, and with it the
  default reference date; then set `stack.reference_date` to the reference of the first
  run (`processed/psi/stack.csv`, `pipeline.log`), so the finished dates stay valid.
- **Clean-up and resuming** as in the ISCE2 pipelines: after a failure the workflow and
  its volume are kept for 3 days, and **RETRY** continues on the same volume (not
  RESUBMIT, which starts on an empty one). The downloader does not download bursts it
  already has, the snap step skips finished dates, and the stamps step runs with `--resume`. Every PSI step
  loads `psi.yaml` from the bucket when it starts: after a config error, upload the
  corrected file and RETRY.
- **Automatic retries.** `snap` retries up to twice, `prep`, `stamps` and `export` once,
  each 2 minutes after the failure (`retryStrategy`, `retryPolicy: Always`). `Always`
  also covers an *Error* of the pod itself, which `OnFailure` does not retry: in the first
  cloud run the snap pod ended in Error because its `wait` container could not reach the
  Kubernetes API ("dial tcp 10.247.0.1:443: connect: connection refused") and needed a
  manual RETRY. A retry repeats only unfinished work (finished SNAP dates are skipped,
  stamps runs with `--resume`). A step that fails for a real reason, e.g. a config error,
  simply fails again once before the workflow stops.
- **Volume size.** Per date for all of Vienna (4 bursts of IW1 + IW2, plus the third burst
  per swath of `slc_bbox`): burst zips ~0.7 GB and the downloader's burst SAFE folders
  ~1.2 GB, plus the PSI run folder (~60 GB exported images and ~30-50 GB StaMPS for
  2020-2024). About 0.5 TB for 2020-2024, ~0.9 TB for 2019-2026. `storage: 1500Gi`
  leaves room for dates that stay ~8 GB complete products. `storage.min_free_gb` (30)
  stops new SNAP dates before the volume is full. Check the storage report of the first
  run and adjust.
- **Time.** First cloud run (2026-12-28, smoke test 2020-01-01..03-31, 14 dates, workflow
  `psi-snap-stamps-kq5v4`, measured with `logs/resources_<step>.tsv`):

  | Step | Time | Peak memory | CPUs (mean) | Notes |
  | --- | --- | --- | --- | --- |
  | `snap` | 46 min (13 dates, 3 at a time) | 21.4 GB | 9.4 of 15 | ~9.2 min per batch of 3, one date alone 8.2 min |
  | `prep` | 3 min | small | 1 | 7.1 million candidates in 80 patches (39 % of the pixels: with 14 dates the amplitude dispersion means little) |
  | `stamps` | 2.0 h | 3.2 GB | 6.9 | steps 1-2 61.5 min at ~1 CPU (fixed since, see "Patches and memory"), step 3 53 min on 15 CPUs, steps 4-8 4 min |
  | `export` | 1 min | | | 3.2 million PS (not representative for 3 months) |
  | volume | | | | 48 GB used: burst zips + SAFE folders 27 GB, StaMPS 18 GB |

  Before that, estimated from the whole-Vienna run on a 16-core WSL machine (3.4 min per
  date with 2 dates in parallel): `prep` ~15 min, pystamps ~4-6 h (5.5 h on WSL
  including three stops at its smaller memory limit), export and compare minutes; plus
  the download (~145 GB of burst zips for 2020-2024, limited by CDSE).
- **Up to ~380 dates** (e.g. 2019-2026). Estimated from the 207-date whole-Vienna run and
  the times of the first cloud run (2026-12-29): SNAP's memory per date does not depend on
  the number of dates; the memory of pystamps and of the export grows with the dates
  (×1.7 for ~345 dates). Step 2 of pystamps takes ~10 ms per candidate with ~380 dates
  (grows linearly with the interferograms), step 3 ~50 ms per PS. No step should be
  OOMKilled:

  | Step | Memory with ~345 dates | Pod limit | Time with ~380 dates |
  | --- | --- | --- | --- |
  | `snap` | ~28.5 GB (4 dates × 7.1 GB) | 40 GiB | ~15.5-17 h (~19.5-22 h with 3 at a time) |
  | `prep` | small (single-threaded) | 16 GiB | ~25 min |
  | `stamps` 1-2 | 34 GiB of pystamps shared by 15 processes | 40 GiB | ~20-30 min (15 patches at once; ~3.5 h on one CPU before) |
  | `stamps` 3 | the largest patches fall back to fewer at once | 40 GiB | ~1.2-1.5 h with 15 patches at once; up to ~5 h if the fallback to 7 or 3 at once lasts for the rest of the step |
  | `stamps` 4 | largest patch ~20 GB with 15 threads | 40 GiB | ~20-30 min |
  | `stamps` 5-8 | ~19 GB per part (~58 kB per candidate) | 40 GiB | minutes |
  | `export` | ~17 GB (207 dates: 10 GB) | 32 GiB | minutes |
  | volume | ~0.85 TB | 1500 Gi | |

  Before 2026-12-28 pystamps ran steps 1-2 and 4 with 4 threads and step 3 with 4 patches
  at once, so 11 of the 15 CPUs stayed idle for ~10-15 h, and the largest patch of step 3
  would have stopped at its 8.5 GiB share and needed a RETRY. The storage report of the
  first run shows the real numbers per step.
- **Images** default to `latest` with `imagePullPolicy: Always`. The PSI run records the
  image's commit (`SNAP_STAMPS_COMMIT`, set by the GitHub build) and the tool versions in
  `processed/psi/logs/versions.json`.
