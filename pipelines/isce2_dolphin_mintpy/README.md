# isce2-dolphin-mintpy pipeline (Argo)

Download → ISCE2 coregistration with ESD (radar coordinates) → dolphin phase linking
→ MintPy corrections → point file. The code of each step lives in its own repository
and runs from its published image:

| Step | Repository | Image |
| --- | --- | --- |
| Download SLCs and orbits | `SLC_downloader` | `ghcr.io/lukas-scharf-plus/slc_downloader` |
| ISCE2, crop, dolphin, MintPy | `isce2-dolphin-minpty` (GitHub: `isce2-dolphin-mintpy`) | `ghcr.io/lukas-scharf-plus/isce2-dolphin-mintpy` |
| Point file with EGMS-style parameters | `mintpy_postprocessing` | `ghcr.io/lukas-scharf-plus/isce2-dolphin-minpty_postprocessing` |

## Files

```
pipelines/isce2_dolphin_mintpy/
├── workflow.yaml             download -> isce -> dolphin -> mintpy -> post-processing
├── configs/                  one pipeline config per Vienna track, paths inside the containers
│   ├── ASC_073/pipeline.yaml
│   ├── ASC_146/pipeline.yaml
│   ├── DES_022/pipeline.yaml
│   └── DES_124/pipeline.yaml
└── README.md
```

## How the pipeline works

`workflow.yaml` runs six steps one after another:

```
download-slc -> download-orbits -> isce -> dolphin -> mintpy -> postprocess
```

| Step | Command in the pipeline image | What it does |
| --- | --- | --- |
| `isce` | `run pipeline.yaml --steps isce crop` | DEM conversion and cut, swath selection, ISCE2 topsStack (NESD) of all bursts covering the AOI. Then the AOI crop in radar coordinates and the water fraction on dolphin's grid |
| `dolphin` | `run pipeline.yaml --steps dolphin subpixel` | phase linking, interferograms, unwrapping (whirlwind) with the water mask. Then, only with `subpixel.enabled: true` in `pipeline.yaml`, the sub-pixel PS positions (`processed/subpixel/`, uploaded); otherwise that step is skipped |
| `mintpy` | `run pipeline.yaml --steps mintpy` | MintPy inputs from dolphin and ISCE2, network inversion, corrections, geocoding |
| `postprocess` | `run_postprocessing.py --run-dir /work/processed` | one GeoParquet point file |

All steps share one volume, mounted at `/work`:

```
/work/
├── input/
│   ├── slc/S1_073_ASC/   .SAFE folders            (download-slc)
│   ├── orbits/           .EOF files               (download-orbits)
│   ├── dem/              dem.tif                  (input artifact, isce step)
│   ├── watermask/        watermask.tif            (input artifact, isce step)
│   └── config/           pipeline.yaml            (input artifact, isce, dolphin and mintpy step)
├── processed/            the pipeline's work_dir
│   ├── isce/             ISCE2 topsStack           (not uploaded, ~5 GB per date)
│   ├── crop/             AOI windows, water fraction -> output artifact
│   ├── dolphin/          dolphin's work directory  -> output artifact
│   ├── mintpy/           MintPy's work directory, incl. pic/ (figures of every step) -> output artifact
│   ├── logs/             all pipeline logs, versions.json -> output artifact
│   └── pipeline_config.yaml                       -> output artifact
├── final/
│   ├── S1_ASC_073_<swaths>_VV_<first>_<last>_<area_name>.parquet  -> output artifact
│   └── S1_ASC_073_<swaths>_VV_<first>_<last>_<area_name>.metadata.json
└── logs/                 argo_<step>.log, peaks, storage_report.txt/.json
```

**Inputs** are files in the artifact bucket. Their keys are the workflow parameters
`dem_key`, `watermask_key` and `pipeline_config_key`. By default the DEM and the water
mask are the same files as in the compass-dolphin pipeline. The DEM is always loaded as
`dem/dem.tif`, so another DEM only needs another `dem_key` (and the matching
`dem_vertical_datum` in the config, see below).

**Outputs** are uploaded unpacked to `<s3_output_prefix>/<workflow name>/processed/...`
and `.../final/`. The workflow name, for example `isce2-dolphin-mintpy-x7k2p`, is unique
per run. The SLCs, orbits and the ISCE2 stack are not uploaded. `processed/logs` is
uploaded after each of the three processing steps, so the logs of a failed step end up
in the bucket too.

**Logs.** Each processing step tees its console output to `/work/logs/argo_<step>.log`
and uploads it to `<s3_output_prefix>/<workflow name>/logs/` (with the storage report).
The pipeline's own detailed logs are in `processed/logs/`: one log per ISCE2 command
in `isce/`, `dolphin.log`, `mintpy.log` and `pipeline.log`. dolphin's own JSON log
is `processed/dolphin/dolphin.log`.

**Storage report.** The exit handler writes the disk use of every input and processed
folder, including the subfolders of `processed/isce`, which show where the space goes,
and the peak volume usage of the `isce`, `dolphin` and `mintpy` steps. It is written to
`<s3_output_prefix>/<workflow name>/logs/storage_report.txt` (and `.json`).

## How to run it

### One-time setup

1. The three images must be published on ghcr.io. Each repository's GitHub workflow
   does this on a push to `main`. Make the packages public, or give the cluster pull access.
2. Upload the configs to the bucket, at the keys of `pipeline_config_key`:

   ```bash
   mkdir -p ~/bucket/WP5_Infrastructure_and_Underground_Safety/argo_configs/isce2_dolphin_mintpy
   cp -r pipelines/isce2_dolphin_mintpy/configs/* \
     ~/bucket/WP5_Infrastructure_and_Underground_Safety/argo_configs/isce2_dolphin_mintpy/
   ```

   Upload it again after every change. The workflow reads the bucket copy.
3. The cluster needs the Kubernetes secret `cdse` with the keys `S3_KEY` and `S3_SECRET`,
   and for the default `slc_mode=bursts` also `USERNAME` and `PASSWORD`: the email
   address and password of your CDSE login, of an account without two-factor
   authentication (see the main README). Without them, submit with `-p slc_mode=full`.
4. For the ERA5 tropospheric correction (`mintpy.troposphericDelay.method: pyaps` in the
   config), the cluster needs the Kubernetes secret `cds` with the keys `CDS_URL` and
   `CDS_KEY`, your Copernicus Climate Data Store credentials. MintPy expects
   `CDS_URL=https://cds.climate.copernicus.eu/api`. MintPy and PyAPS read the
   credentials only from `~/.cdsapirc`, so the mintpy step writes that file from the
   two variables before MintPy starts. The secret is optional for the workflow. Without
   it, set `mintpy.troposphericDelay.method: "no"` in the config, otherwise the ERA5 step fails.

### Submit

Defaults: ascending track 73, 2019-01-04 to 2026-04-29, greater Vienna.

```bash
argo lint pipelines/isce2_dolphin_mintpy/workflow.yaml
argo submit pipelines/isce2_dolphin_mintpy/workflow.yaml --watch
```

Other dates or parameters:

```bash
argo submit pipelines/isce2_dolphin_mintpy/workflow.yaml -p start_date=2024-01-01 -p end_date=2024-12-31

# every pixel, not only MintPy's mask, and without the per-date standard deviations
argo submit pipelines/isce2_dolphin_mintpy/workflow.yaml -p postprocess_all_pixels=true \
    -p postprocess_exclude="displacement_crlb"
```

- `platforms`: satellites to download, `all` (default) or e.g. `S1A`, `"S1C S1D"`.
- `slc_mode`: `bursts` (default) downloads only the bursts covering `slc_bbox`, about
  1.2 GB per date on disk (0.7 GB download) instead of 8 GB, and a complete product for
  a date whose bursts are missing from the catalogue or fail. `full` downloads complete products only and needs
  only the S3 keys. ISCE2 gives the same stack from both. That was tested with bursts
  cut from complete products; check the first run with real CDSE bursts (SLC_downloader
  `tools/compare_with_isce2.py`).
- `slc_max_retries`: attempts per burst (default `8`; the downloader's own default is 3).
  CDSE's burst service sometimes fails about half of all requests with HTTP 500 for hours
  (2026-12-21/22). A date needs all of its bursts, so with 3 attempts a third of the dates
  then fell back to the 8 GB complete product. 8 attempts wait up to about 10 minutes per burst.
- `slc_second_pass`: `true` (default) runs the downloader a second time in the same pod if
  a date fell back to a complete product or failed, with `--replace_full_with_bursts`. It
  reuses the burst zips of the first pass, downloads only the missing bursts and deletes a
  complete product once the burst folders of its date are built. A complete product whose
  bursts fail again stays (ISCE2 handles mixed stacks), and failed dates are retried. After
  a clean first pass nothing happens. It needs a downloader image with that option; with an
  older image the step logs a warning and keeps the result of the first pass. Both passes go
  into `download-slc.log`.
- `area_name`: name of the area in the point file name and metadata (default `vienna`).
- `postprocess_exclude`: attribute groups or columns to leave out, separated by spaces.
  The groups are listed in the `mintpy_postprocessing` README.
- `postprocess_all_pixels`: `true` writes every pixel, not only those in MintPy's final mask.

### The four Vienna tracks (2019-2026)

`configs/` has one config per Sentinel-1 track that covers all of Vienna. All four use
the processing settings of the best track-73 run and differ only in `paths.slc_dir` and
comments, so the tracks can be compared and combined. Per track, set three parameters
(`pipeline_config_key` below `WP5_Infrastructure_and_Underground_Safety/argo_configs/isce2_dolphin_mintpy/`):

| Track | `orbit_state` | `relative_orbit` | `pipeline_config_key` | Swaths over Vienna |
| --- | --- | --- | --- | --- |
| ASC 73 | `ascending` | `73` | `.../ASC_073/pipeline.yaml` | IW1, IW2 |
| ASC 146 | `ascending` | `146` | `.../ASC_146/pipeline.yaml` | IW3 (from the orbit geometry only) |
| DES 22 | `descending` | `22` | `.../DES_022/pipeline.yaml` | IW1 |
| DES 124 | `descending` | `124` | `.../DES_124/pipeline.yaml` | IW2, IW3 (from the orbit geometry only) |

```bash
P=WP5_Infrastructure_and_Underground_Safety/argo_configs/isce2_dolphin_mintpy
argo submit pipelines/isce2_dolphin_mintpy/workflow.yaml -p orbit_state=descending \
    -p relative_orbit=124 -p pipeline_config_key=$P/DES_124/pipeline.yaml -p slc_second_pass=true
```

- **Dates.** The defaults 2019-01-04 to 2026-04-29 give about 345 dates. If you move the
  end date: precise orbits (POEORB) come about 3 weeks after a date and ERA5 about 5 days
  after, so an end date in the last weeks gets restituted orbits, and MintPy's ERA5 step
  can fail for the newest dates.
- **First run of a new track.** Tracks 146 and 124 have not been processed yet, and their
  swaths come from the orbit geometry only. Run one month first (`-p end_date=2019-01-31`).
  Within a few hours it shows whether the bursts download, which swaths ISCE2 uses and
  whether the AOI is covered completely.
- **One run at a time.** Only one big step fits on the node, so a second workflow waits
  Pending, and its 5,000 GiB volume is kept (and paid for) while it waits.
- **What to expect for 2019-2026** (scaled from the 5-year run of track 22, 211 dates):
  dolphin about 40 hours (most of it phase linking), MintPy about 10 hours,
  download and ISCE2 about 1.6 times as long as for 5 years; volume about 3.9 TB (see
  "Volume size"). In IW3 the AOI is about 20 % wider in radar pixels, so tracks 146 and
  124 need somewhat more time, disk and memory.
- **Pipeline image.** The mintpy step needs an `isce2-dolphin-mintpy` image with the
  conversion of dolphin's time series a few dates at a time (see "Resources"); an older
  image runs out of memory there. The step pulls the image when it starts, about 3 days
  after the submission.

## Configuration notes

- **Config paths** must be paths inside the containers (`/work/...`). The download step
  writes to `/work/input/slc/S1_<track, 3 digits>_<ASC|DES>`, which must match `paths.slc_dir`.
- **DEM datum.** `paths.dem_vertical_datum` must match the DEM loaded with `dem_key`.
  The default `cop_dem.tif` already holds WGS84 ellipsoid heights. It reads 221.5 m at
  Stephansdom, which is the Copernicus EGM2008 height plus the 44.7 m geoid undulation.
  The config therefore says `dem_vertical_datum: ellipsoid`. With a geoid DEM, for example
  the original Copernicus tiles, set `egm2008`, and the pipeline converts it.
- **AOI.** `aoi.bbox` is the same area as the dolphin bounds of the compass-dolphin
  pipeline. ISCE2 processes every burst overlapping it, in the swaths whose real
  footprints cover it. dolphin and MintPy only process the AOI itself.
- **Volume size.** Measured in the 5-year server run of greater Vienna (209 dates, the
  settings of `configs/ASC_073/pipeline.yaml` then, with `max_bandwidth: 6`): per date
  about 6.5 GB ISCE2 and 1.9 GB dolphin (less with the current `max_bandwidth: 4`, which
  makes 4 instead of 6 interferograms per date, so the estimate is on the safe side),
  plus about 1.2 GB bursts (measured on disk for track 73, 2019-2026; 8 GB for a date
  that falls back to the complete product) and about 1.5 GB MintPy (calculated), plus
  about 10 GB fixed geometry. Nothing is deleted during the run, so the peak is the sum:
  about 4.3 TB for 2019-01 ... 2026-11 (378 dates) with bursts only. Every date that
  stays a complete product adds about 6.6 GB. Set `storage` under
  `volumeClaimTemplates` accordingly and check the storage report of the run.
- **MintPy options.** In the `mintpy` section of `pipeline.yaml`, every key that starts with
  `mintpy.` is an original `smallbaselineApp.cfg` option, passed to MintPy unchanged. Any
  MintPy option can be added there; see the isce2-dolphin-minpty README. An explicit
  `mintpy.reference.date` must be a date of the processed period. The isce step checks
  this before ISCE2 starts. Figures of every MintPy step are in `processed/mintpy/pic/`.
- **Reference point.** MintPy only accepts a `mintpy.reference.lalo` that is reliably
  unwrapped in every interferogram (`maskConnComp.h5`). With ~1,400 interferograms one
  bad interferogram is enough to mask a pixel out, and which pixels pass depends on the
  stack. Radetzkyplatz passed in the server's 2019-2026 run of track 73 (ISCE2 reference
  date 20221004). It was masked out in the first Argo run (reference date = first date,
  so the grid is shifted by a pixel, and other dates), and MintPy stopped after 5 hours.
  Since the isce2-dolphin-mintpy image of 2026-12-28, the pipeline then uses the best
  valid pixel within `reference_search_radius_m` (`mintpy` section, default 100 m). It
  logs a warning and saves the configured and the used pixel in
  `processed/mintpy/reference_point.json`; use that file to check that the tracks of a
  decomposition are referenced to the same place.
- **Resources.** isce, dolphin and mintpy may use 15 CPUs (limit 15) and request 14; they
  get 40 GiB (request = limit). The cloud machine has 16 CPUs and 64 GB, but the node's
  system pods, Argo's `wait` sidecar and other pods on the node (such as the Jupyter
  server) reserve part of it: requests of 15 CPUs / 56 GiB, then 14 CPUs / 52 GiB and
  48 GiB left the isce pod Pending ("Insufficient cpu", "Insufficient memory").
  `tools/memory_probe.yaml` found that 40 GiB fits and 42 GiB does not (2026-12-22); run
  it again if the node or what runs on it changes. Every step requests the memory of its
  limit: Kubernetes reserves it, so a pod is not the first to be evicted
  when the node runs short of memory (the limit stays the hard cap). Above the CPU limit a
  pod is only slowed down. The config matches the 15 CPUs: `isce.num_proc ×
  isce.omp_threads` = 5 × 3, `dolphin.worker_settings.threads_per_worker` and
  `dolphin.unwrap_options.whirlwind_options.num_threads` = 15 (3 unwraps share them),
  `mintpy.compute.numWorker` = 14, and the memory: `dolphin_run.memory_gb` 38,
  `mintpy.compute.maxMemory` 30. MintPy's own steps work in blocks, and so do the
  pipeline's conversion and re-referencing of dolphin's time series since the
  isce2-dolphin-mintpy commit "Write dolphin's time series for MintPy a few dates at a
  time" (2026-12-24): under 1 GB for all of Vienna, whatever the number of dates. Images
  from before held the whole series twice (2 x dates x pixels x 4 bytes): 32 GB with
  211 dates, which fits, but about 52 GB with 2019-01 to 2026-04 (about 345 dates), which
  does not. The postprocess step requests 32 GiB
  (2 CPUs): a block of 256 radar rows needs about 20 bytes per point and date plus 2-3 GB,
  so 32 GiB fits 2019-01 to 2026-04 with up to about 4.5 million points per block
  (16 GiB only about 2 million). It cannot run next to a big step either. If a pod still stays Pending, lower the request that the
  message names, or check what else runs on the node (`kubectl describe node`, sections
  "Allocatable" and "Allocated resources"). Only one big step fits on the node at a time,
  so a second workflow waits Pending until the first one's big step has finished.
- **dolphin options.** The `dolphin` section of `pipeline.yaml` uses dolphin's own config
  structure, and every dolphin option can be set there. The isce2-dolphin-minpty file
  `config/dolphin_options_reference.yaml` lists them all. Unwrapping uses whirlwind
  (whirlwind-insar 0.10.0), like the compass-dolphin pipeline.
- **Images** default to `latest` with `imagePullPolicy: Always`. Pin `sha-<commit>`
  tags for reproducible runs. The pipeline image records its commit in
  `processed/logs/versions.json` and in the point file's metadata.
- **Clean-up and resuming.** After a success, the workflow and its volume are deleted after
  5 minutes. After a failure, both are kept for 3 days (`ttlStrategy.secondsAfterFailure`,
  `volumeClaimGC: OnWorkflowSuccess`). Within those 3 days, **RETRY** in the Argo UI (or
  `argo retry <workflow name>`) runs the failed step and the ones after it again on the
  same volume; finished steps are not repeated. The steps continue where they stopped: the
  download skips complete files, ISCE2 skips finished run files, dolphin skips finished
  ministacks, and mintpy keeps a complete `ifgramStack.h5` and an unchanged `timeseries.h5`.
  Writing the stack took 4.4 h for all of Vienna until December 2026; the faster writer of
  the image from 2026-12-28 on should need about half an hour (20 minutes on the server).
  Do not use RESUBMIT for this, it starts a new workflow on an empty volume.
  **Config changes and RETRY.** isce, dolphin and mintpy each load `pipeline.yaml` from the
  bucket, so after a config error: fix the file in the bucket, then press RETRY. The steps
  that run again use the new file. Change only options of the failed step and the ones
  after it. The aoi, isce or crop options of the stack on the volume are fixed once the isce
  step has run. Two limits:
  - A RETRY keeps the workflow spec it was submitted with. Workflows submitted before
    2026-12-28 load the config only in the isce step, so a RETRY of their dolphin or mintpy
    step still uses the volume's copy.
  - What does change on a RETRY is the image (`:latest`, `imagePullPolicy: Always`).
  After the 3 days, or when you delete the workflow, the volume is deleted as well; the
  disk is paid for until then. The uploaded outputs stay in the bucket.
  Automatic restarts: a dolphin pod that Kubernetes kills for lack of memory (`OOMKilled`, exit
  code 137) is started again, at most twice (`retryStrategy` of the dolphin step; needs Argo
  3.2 or newer for `expression`). The volume still exists then, so dolphin continues
  after its finished ministacks. When only the dolphin process is killed, not the whole
  container, the pipeline restarts dolphin itself (`dolphin_run.max_restarts` in
  `pipeline.yaml`, default 3). Both only help while phase linking runs; see the
  isce2-dolphin-mintpy README, "3. dolphin", paragraph "Memory".
- **Memory of dolphin.** Before dolphin starts, the pipeline estimates the memory peak of
  phase linking and stops if it is above `dolphin_run.memory_gb` (38 GB in this config;
  without it 80 % of the pod's limit), with a suggested `block_shape`. The budget does not
  limit dolphin while it runs. dolphin's memory use is logged every 60 s to
  `processed/logs/dolphin_memory.tsv` (uploaded with the logs). With this config
  (strides 1 x 1, half window 7 x 3, 512 x 512 blocks, ministacks of 20) the estimate is
  about 24 GB, because a ministack never holds more than 20 new plus 10 compressed SLCs
  (29 for 5 years, 30 for 2019-2026); 256 x 256 blocks would need about 10 GB. The
  5-year run of track 22 with ministacks of 15 (estimate 20 GB) peaked at 25.7 GB, so
  expect about 30 GB with 20.
  After phase linking, dolphin's time-series inversion solves
  `timeseries_options.num_parallel_blocks` blocks of 256 x 256 pixels at once, and each
  block holds all interferograms. With dolphin's default of 4 the end of the 5-year run
  (834 interferograms) peaked at about 22 GB; 2019-01 to 2026-04 has about 1,400, so
  the configs set 2. That does not change the results. A kill there is not covered by the
  restarts, which only help during phase linking.
