---
name: sflux
description: >-
  Set up, check, and troubleshoot SCHISM atmospheric forcing (the sflux/ directory, nws=2)
  for Bay-Delta runs. Use for creating sflux links with create_sflux_links, writing or
  editing the sflux links yaml, choosing between atmospheric products (DWR/DMS, NARR, HRRR)
  across the 2020 transition, forecast/hindcast transitions and two-source setups, preparing
  new sflux netCDF files (variables, units, pressure at MSL, downwelling radiation), and
  diagnosing sflux aborts such as "nx and/or ny mismatch", "missing dataset" or
  "no appropriate time exists".
---

# SCHISM atmospheric forcing (sflux)

## When to use this skill

Use it for anything about the `sflux/` directory of a run: which files go there, how they are
named, where they come from, and why SCHISM rejects them. Typical requests:

- "make the sflux links for this run" / "set up my sflux config"
- "the run dies with `nx and/or ny mismatch`" / "`missing dataset: sflux/sflux_air_1.1.nc`"
- "`no appropriate time exists for: sflux_air_1`"
- "my run spans 2019–2021, which atmospheric product do I use?"
- "set up a forecast run that continues past the end of the main product"
- "I want to make sflux files from ERA5 / WRF / another product"

The focus is the **clinic** (baroclinic) run, which uses the full sflux: air, rad and prc. The
tropic (barotropic) warm-up uses only `sflux_air_*` (`ihconsv=0`, `isconsv=0` in
`param.nml.tropic`), so rad/prc there are present but unread. Prepare for clinic; tropic then
comes along.

## What SCHISM reads

`nws=2` in `param.nml` turns on sflux. SCHISM then reads `sflux/sflux_inputs.txt` (a namelist,
usually the boilerplate copied by `prepare_schism` from `templates/bay_delta/sflux_inputs.txt`)
and up to two **sources** per file type:

| File stack | Read when | Variables (default names) |
|---|---|---|
| `sflux_air_{1,2}.N.nc` | always with `nws=2` | `uwind`, `vwind`, `prmsl`, `stmp`, `spfh` |
| `sflux_rad_{1,2}.N.nc` | `ihconsv=1` (heat exchange) | `dlwrf`, `dswrf` |
| `sflux_prc_{1,2}.N.nc` | `isconsv=1` (salt exchange / evap-precip) | `prate` |

`N` is the stack number starting at 1. Each file also needs `time(time)`, `lon(ny_grid,nx_grid)`,
`lat(ny_grid,nx_grid)` and dimensions `nx_grid`, `ny_grid`. Variable names can be remapped in
`sflux_inputs.txt` (`prmsl_name`, `dswrf_name`, ...); dimension names cannot.

The variable list is in the SCHISM sflux docs
(https://schism-dev.github.io/schism/stable/input-output/sflux.html) and the units table in
`docsrc/topics/files_and_directories.rst`. The *typical mistakes* are not listed there:

| Variable | Requirement | Typical mistake |
|---|---|---|
| `prmsl` | Pressure **reduced to mean sea level**, **Pa** (~101 325) | Surface pressure (`sp`, `PRES` at surface) — wrong over terrain; hPa/mb (~1013) |
| `stmp` | 2 m air temperature, **K** (~280–300) | °C |
| `spfh` | 2 m **specific** humidity, kg/kg (~0.005–0.015) | Relative humidity or dew point supplied instead; must be converted |
| `uwind`, `vwind` | 10 m, m/s, **eastward/northward** (math convention) | Speed/direction or grid-relative components (see `windrot_geo2proj.gr3`) |
| `dswrf`, `dlwrf` | **Downwelling** shortwave / longwave at surface, W/m² | **Net** radiation (e.g. ERA5 `ssr`/`str` instead of `ssrd`/`strd`); accumulated J/m² not divided by the accumulation period |
| `prate` | Precipitation **rate**, kg/m²/s (≈ mm/s) | Accumulated depth (m or mm per period) |

Other file rules:

- `time` is days since the `base_date` attribute on `time`, e.g. `base_date = 2016, 4, 27, 0`.
  Only year/month/day are used; the hour is ignored. **Files are assumed UTC**; the model offset
  comes from `utc_start` in `param.nml` (Bay-Delta uses `utc_start = 8`, PST).
- Because of the UTC offset and time interpolation, data must extend **past the run end**. Link
  at least one extra day beyond `rnday`.
- Grids may differ between air, rad and prc and between source 1 and 2, but **within one stack
  (e.g. every `sflux_air_1.*`) nx/ny must be identical** — see Ordering below.
- The lon/lat grid must cover `hgrid.ll` and use a consistent longitude convention
  (e.g. both in [-180, 180]).
- Consecutive time records within the stack must be closer than `*_max_window_hours` in
  `sflux_inputs.txt` (our template: air 120 h, rad and prc 24 h).

## Our data and the 2020 transition

DWR-internal users point at shared copies on the clusters; external users get the
[CNRA atmospheric collection](https://data.cnra.ca.gov/dataset/bay-delta-schism-atmospheric-collection-v2-0).
Products in the standard config:

| Label | Covers | Used for | Notes |
|---|---|---|---|
| DMS (`baydelta_schism_air_YYYYMMDD.nc`) | 2004 → ~2020 | air | DWR-processed air product |
| NARR (`narr_rad.*`, `narr_prc.*`) | 2009 → ~2020 | rad, prc | Coarse; **not recommended for wind** |
| HRRR (`hrrr_YYYYMMDD00.nc`) | 2020 → | air, rad, prc | One file holds all variables; the same file is linked as air, rad and prc |

DMS/NARR and HRRR have **different nx/ny**, so a single run cannot cross between them within
one stack. The example config `examples/create_sflux_links/sflux_hpc5.yaml` sets `use_after`
dates so that a 2010s run stays wholly on DMS/NARR; a 2020s run should move the HRRR `use_after`
dates so it is wholly on HRRR. That config works on either side of 2020; a run that straddles the
transition must be **split into two runs** (stop and hotstart) with links rebuilt for each piece.

## Creating sflux links

Utility: `bdschism/bdschism/create_sflux_links.py`, CLI `create_sflux_links` (also
`bds create_sflux_links`). Run in the `schism` conda environment from the study directory.

```bash
mkdir sflux        # prepare_schism normally creates it and copies sflux_inputs.txt
create_sflux_links --config /path/to/sflux_links_config.yaml --dest ./sflux \
    --sdate 2016-04-27 --edate 2016-09-02
```

Arguments:

- `--config` — sflux links yaml. If omitted, `sflux_config` from the bdschism settings is used.
  The intent is that each site keeps **one central config** describing where its atmospheric
  archive lives; studies point to it rather than copying it.
- `--sdate`, `--edate` — inclusive day range. Default to `run_start_date` / `run_end_date` from
  settings. Choose `--edate` at least one day past the model end.
- `--dest` — must already exist (default `./sflux`).
- `--pad/--nopad` — stack-number formatting. **Must match the SCHISM build** (see below).
- `--logdir`, `--debug` — standard bdschism logging.

Config format (read with `schimpy.schism_yaml`, so `env:` substitution works):

```yaml
env:
    sflux_root: /scratch/nasbdo/modeling_data/atmospheric
sflux_specification:
   air:
       - label: DMS
         directory: "${sflux_root}/atmospheric_dwr"
         rel_path: "baydelta_sflux_v20220916/baydelta_schism_air_{year:4d}{month:02d}{day:02d}.nc"
         use_after: 2004-01-01
       - label: HRRR
         directory: "${sflux_root}/atmospheric_hrrr"
         rel_path: "{year:4d}/hrrr_{year:4d}{month:02d}{day:02d}00.nc"
         use_after: 2021-01-01
   rad: [...]
   prc: [...]
```

Behavior worth knowing:

- One file per calendar day; `rel_path` is formatted with `year`, `month`, `day`.
- For each day the source with the latest `use_after <= day` is chosen. A day before every
  `use_after` falls back to the earliest source (it is not skipped).
- Every link is written as source **1** (`sflux_<par>_1.N.nc`). The tool does not create
  `_2` links.
- A missing source file raises immediately; existing links are left alone (re-running does not
  overwrite — clear `sflux/` of stale `*.nc` first).
- Link vs copy comes from `link_style` in bdschism settings; Linux uses `symlink`.

### Pad or no pad

SCHISM builds the file name as `sflux/<name>.<N>.nc`. Since SCHISM commit `be0fcd27`
(2025-04-29) `N` is **unpadded** (`sflux_air_1.1.nc`); older builds expected four digits
(`sflux_air_1.0001.nc`). `create_sflux_links` defaults to unpadded (`--nopad`); `--pad` is for
older builds. Padding is a CLI flag only, not a yaml key; the example yamls carry a comment about
it. The symptom of a mismatch is `missing dataset: sflux/sflux_air_1.1.nc` (or the 0001
form) at startup. Ask which SCHISM build the user runs if it is not evident.

## Ordering: the nx/ny rule

SCHISM discovers a stack by probing `.1`, `.2`, ... until the first missing number, then opens
**every** file in the stack and halts with `nx and/or ny mismatch!` if any differs from file 1
— regardless of whether that file's times fall inside the run. Consequences:

- A run's stack must be one product (one grid) per source. Leftover links from a previous
  setup that point at another product will kill the run even if they are outside the window.
- A gap in numbering silently ends the stack; later files are ignored, and the run fails later
  with `no appropriate time exists` instead.
- Files are concatenated in stack order. Where times repeat, the **later** file wins; files
  must be chronological.
- `no appropriate time exists for: sflux_air_1 ... first time available ... last time available`
  means the stack does not bracket the model time (wrong dates, no extra day at the end, or a
  stack that stopped at a gap). Convert the Julian days in the message to dates to see which.

The pre-run check `test_suite/test_sflux.py` (`pytest <BayDeltaSCHISM>/test_suite --sim_dir=.`,
marker `prerun`) tests nx/ny consistency per stack (type and source) and base_date vs stack
number (stack 1 is the reference). It accepts padded or unpadded numbers and checks source 2
only if present. Recommend it before launching.

## Forecasts, transitions and two sources

SCHISM allows two sources per type. Source **1** is mandatory and **must cover the whole run**.
Source **2** is optional, may cover only part of the run, may be a smaller grid, and is blended
99:1 in its favor where it has data (`*_relative_weight` in `sflux_inputs.txt`). Where source 2
has no time bracket, or a node falls outside its grid, source 1 alone is used. Both stacks start
at `.1` and may have different lengths and grids. "1 = larger, 2 = smaller" in the SCHISM docs
is about spatial coverage; in practice the decisive rule is that 1 must span the run.

Deciding a forecast or product transition:

1. **Same nx/ny for the main (early) product and the forecast/later product** — keep one
   source: point the links for later days at the forecast files (in the config, a second entry
   with `use_after` at the transition). See `examples/create_sflux_links/sflux_hpc5_forecast.yaml`.
   The forecast must be **full**: air, rad and prc for every day from its `use_after` through
   the run end plus one day, because HRRR or another main product may not cover that period.
2. **Different nx/ny** — two sources are required:
   - source 1 = the product that is *available over the whole run*, even if less preferred —
     typically the forecast product, extended/extrapolated back over the hindcast period;
   - source 2 = the main product, which is preferred but **cuts off earlier** (it is source 2
     because it ends, not because its grid is small).
   SCHISM then uses the main product while it exists and falls back to the forecast after.
3. **Historical runs crossing a product change with different grids** (e.g. 2020) — so far we
   start and stop: split the run and manipulate `use_after` so each piece is wholly on one
   source.

No worked two-source example exists yet in this repository, and `create_sflux_links` only
writes source 1. A two-source setup needs `_2` links created separately (or an extension of the
tool); say so rather than implying the tool handles it.

## Inspecting files

The `schism` environment has `xarray`/`netCDF4`; `ncdump -h` may also be available.

```python
import xarray as xr
ds = xr.open_dataset("sflux/sflux_air_1.1.nc")
print(ds.sizes, ds.time.attrs.get("base_date"))
print(float(ds.prmsl.mean()), float(ds.stmp.mean()), float(ds.spfh.mean()))  # ~1e5 Pa, ~290 K, ~0.01
```

Sanity ranges catch most unit errors faster than reading metadata. Do not launch scans over
whole archives on shared drives; give the user the command instead.

## Assumptions not to make silently

- Do not assume the padded/unpadded naming; it depends on the SCHISM build.
- Do not assume an unused file is harmless — any file in the stack is dimension-checked.
- Do not assume "pressure" or "radiation" in a new product means MSL pressure or downwelling
  flux; check standard names and magnitudes.
- Do not assume the time zone of a product; sflux is UTC with `utc_start` doing the shift.
- Do not recommend NARR for wind.
- Do not claim a two-source configuration is a tested recipe here.

## Supporting files

- `SOURCE_MAP.md` — where each behavior lives in bdschism, the templates, the pre-run tests and
  the SCHISM Fortran source (with approximate line numbers).
