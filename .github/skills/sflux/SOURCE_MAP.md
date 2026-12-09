# sflux — source map

Paths are relative to their repository root. Line numbers are approximate (taken from the
versions current when this skill was written) and will drift; search by symbol name when they
do. The SCHISM source tree may not be present on the user's drive — if absent, rely on the
SCHISM docs and this map, and say the reference is unverified.

## bdschism

### `bdschism/bdschism/create_sflux_links.py`

| Symbol / line (~) | Role |
|---|---|
| `op_dic`, `os_name` (~16–17) | Link operations (`symlink`, `copy`) selected by platform |
| `--pad/--nopad` option (~114) | Four-digit vs unpadded stack numbers; default unpadded |
| `create_sflux_links` (~119) | CLI entry point and worker |
| config resolution (~160–185) | `--config`, else `sflux_config` from bdschism settings |
| date defaults (~190–205) | `run_start_date` / `run_end_date` from settings when `--sdate`/`--edate` omitted |
| `link_style` (~223) | Copy vs symlink from settings |
| day loop (~232) | Inclusive `sdate`..`edate`, one file per day |
| `use_after` selection (~240–253) | Latest `use_after <= day`; earliest source if none |
| `link_str` (~264) | Always writes `sflux_<par>_1.<N>.nc` (source 1 only) |

Registered as `create_sflux_links` in `bdschism/pyproject.toml` (~115) and in
`bdschism/bdschism/__main__.py` (~143).

### `bdschism/bdschism/config/bds_config.yaml`

`link_style` per platform (`Windows: copy`, `Linux: symlink`). Site settings may add
`sflux_config`, `run_start_date`, `run_end_date`.

## Templates and examples

| Path | Role |
|---|---|
| `templates/bay_delta/sflux_links_config.yaml` | NARR air/rad/prc → HRRR at 2020-01-01 |
| `examples/create_sflux_links/sflux_hpc5.yaml` | DMS air + NARR rad/prc → HRRR at 2021-01-01; comments explain `use_after` set so a 2010s run stays on DMS/NARR, and NARR is not recommended for wind |
| `examples/create_sflux_links/sflux_hpc5_forecast.yaml` | HRRR archive into a same-grid forecast; `env: sflux_forecast` placeholder for the forecast location |
| `templates/bay_delta/sflux_inputs.txt` | Boilerplate namelist: weights, `*_max_window_hours`, `fail_if_missing`, variable names |
| `templates/bay_delta/main_bay_delta.yaml` (`copy_resources`) | Copies `sflux_inputs.txt` into the study |
| `templates/bay_delta/param.nml.clinic` | `nws = 2`, `ihconsv = 1`, `isconsv = 1`, `utc_start = 8` |
| `templates/bay_delta/param.nml.tropic` | `nws = 2`, `ihconsv = 0`, `isconsv = 0` (air only) |

## Pre-run tests

| Path | Covers |
|---|---|
| `test_suite/test_sflux.py::test_sflux_dimensions` | nx/ny consistent within each stack (type and source); padded or unpadded numbers; source 2 optional |
| `test_suite/test_sflux.py::test_sflux_base_date_consistency` | Stack starts at 1; `base_date` of stack n is n − 1 days after stack 1 |
| `test_suite/conftest.py` | `--sim_dir`, `--sflux_dir` options |
| `test_suite/readme.md` | `pytest <BayDeltaSCHISM>/test_suite --sim_dir=.` |

## Documentation

| Path | Content |
|---|---|
| `docsrc/topics/atmospheric.rst` | Data sources, CNRA portal link, using `create_sflux_links` |
| `docsrc/topics/files_and_directories.rst` | `sflux/` layout, example link listing, units table |
| `docsrc/tables/schism_error_solutions.csv` | Known sflux aborts: missing `sflux_inputs.txt`, `no appropriate time exists` |
| SCHISM manual | https://schism-dev.github.io/schism/stable/input-output/sflux.html |

## SCHISM source — `src/Hydro/sflux_9c.F90`

| Symbol / line (~) | Answers |
|---|---|
| header notes (~296–335) | Required `base_date`; grids may differ by type/source but not within; two-source rules; `max_window_hours`; longitude consistency |
| `netcdf_io` defaults (~1311–1410) | `max_files = 9999`, `max_times`; per-type `relative_weight`, `max_window_hours`, `fail_if_missing`, file and variable names; `namelist /sflux_inputs/` |
| `get_wind`, `get_rad`, `get_precip_flux` (~1414, ~1564, ~1697) | Which variables each stack supplies |
| `get_dataset_info` (~1913) | Existence check of stack `.1`; `missing dataset` abort (~1942) |
| `get_file_name` (~2036) | Unpadded `sflux/<name>.<N>.nc` since commit `be0fcd27` (2025-04-29) |
| `get_times_etc` (~2080) | Stack discovery until first missing number; `nx and/or ny mismatch!` (~2135) over every file; repeat-time handling (later file wins) |
| `get_file_times` (~2213) | `base_date` read; hour ignored |
| `get_sflux_inputs` (~2878) | Reads `sflux/sflux_inputs.txt`; `utc_start` |
| `get_sflux_data` (~2955) | `no appropriate time exists` abort; window check against `max_window_hours` |
| `combine_sflux_data` (~3133) | Source 1 required; source 2 used where bracketed and inside its grid (`bad_node_2`); weighted blend |

## Run output for diagnosis

| File | Answers |
|---|---|
| `outputs/fatal.error` | The sflux abort message |
| `outputs/mirror.out` | Datasets found, `num_files`, `num_times`, first/last time per stack, active namelist values |
