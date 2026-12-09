# BayDeltaSCHISM agent guidance

BayDeltaSCHISM is the integration and workflow layer for Bay-Delta SCHISM modeling.

It contains higher-level model setup, preprocessing workflows, configuration, and Bay-Delta-specific application logic. Reusable functionality should remain in the package that owns it rather than being reimplemented here.

## Package ownership

The main package boundaries are:

| Project | Responsibility |
| --- | --- |
| `vtools` | General time-series manipulation and tidal/time-series algorithms |
| `dms_datastore` | Retrieval, storage, registry, and management of time series |
| `schimpy` | Reusable SCHISM preprocessing and SCHISM file/configuration functionality |
| `bdschism` | Bay-Delta-specific SCHISM functionality and workflow integration |

`bdschism` is contained within this repository.

When working across these packages, use the owning package for implementation details and BayDeltaSCHISM for workflow and application decisions.

Do not duplicate functionality that properly belongs in `vtools`, `dms_datastore`, or `schimpy`.

## Dependency policy

- Assume the established scientific Python/tool stack is available.
- Do not program indirect dependencies on HEC-DSS.
- Do not add to the spatial dependency stack without a specific need.
- Do not add to the plotting dependency stack without a specific need.
- `schimpy` may currently depend on `dms_datastore`, but this is transitional. Do not add new dependencies in that direction.

## Coding practice

- Plan before coding.
- Keep functions single-purpose.
- Keep functions testable.
- Do not refactor outside the scope of the requested work. Alert the user if broader refactoring appears warranted.
- Do not contract existing documentation.
- Preserve NumPy-style documentation; repair it when interfaces change.
- Prefer explicit errors such as `ValueError` over elaborate recovery from invalid arguments.
- Avoid making inference from surrounding files the only way to use an API. Inference may be a convenience, but important inputs should also be supplyable explicitly.
- Assume the established tool stack exists; do not add elaborate defensive discovery for expected dependencies or executables.

## Data access

For Bay-Delta workflows, prefer repository-aware time-series access rather than direct Pandas file reading.

Typical access is through:

- `read_ts_repo(station_id, param, subloc, repo)` for repository data
- `read_ts(file_or_pattern)` for explicit files or patterns

For continuous time series, `force_regular` is usually expected to remain enabled. If irregularity appears, report and solve the underlying problem rather than silently disabling regularization.

Interfaces and repositories are expected to guarantee regularity; individual scripts should not reimplement this.

Typical repository selection for applied chores:

- screened repository for continuous flow, EC, and elevation data
- structures repository for gates and barriers

Avoid direct `pandas.read_*` ingestion when project readers provide handling for flags, missing-value conventions, comments, and metadata.

Scripts may support direct file acquisition as an alternate path, but Bay-Delta station and repository names may be known by preparation scripts when appropriate.

## Shared time-series conventions

Use `vtools` implementations for established time-series operations rather than recreating them locally.

Important examples include:

- prioritized merging and tiling
- tidal filtering
- interval comparison and division
- conservative interpolation of daily or monthly averages

Use lower-case frequency strings such as:

`min`, `h`, `d`, `s`

For tidal filtering, the established pattern is:

```python
from vtools import cosine_lanczos
tsave = cosine_lanczos(ts, "40h")
```

For interval operations, use established helpers such as `compare_interval` and `divide_interval`.

For interval creation, prefer helpers such as `days(1)`, `hours(3)`, or `pd.to_timedelta(...)` rather than hard-wiring implementation details.

For interpolating daily or monthly averages, use the established histogram-conserving functionality in `vtools`, including positivity controls when needed.

For prioritized merging or tiling, use the established `vtools` merge functionality and understand the `names` argument rather than reimplementing merge logic.

## Command-line interfaces

For commands that operate on data:

- provide a workhorse function where practical so the operation can be used independently of the CLI
- let the CLI or wrapper validate arguments and open external inputs
- provide informative `-h` and `--help`
- use `@click.help_option("-h", "--help")`
- configure logging at the CLI entry point when logging is used

The suite uses a hierarchical CLI structure. When adding a command, check whether registration is required in:

- the local package project configuration
- `__main__.py`
- the higher-level `bdschism` command hierarchy

Remind the user when all three registrations are required.

## Logging

Use the existing logging configuration machinery rather than inventing a local logging framework.

Logging should normally be configured at the entry point.

Typical options include:

- `--logdir`
- `--debug`

A typical configuration pattern is:

```python
configure_logging(
    package_name="bdschism",
    level=logging.DEBUG if debug else logging.INFO,
    logdir=Path(logdir) if logdir else None,
    logfile_prefix="cli package or command name",
)
```

The canonical example includes the guard in `bdschism/__init__.py` and functions in `logging_config`.

## Testing

- Code tests use `pytest`.
- Use the SCHISM environment for formal or informal testing.
- Tests requiring web connectivity should be marked `integration`.
- GitHub Actions should normally exclude integration tests.
- User-launched `pytest tests` should still be able to run them when appropriate.
- The separate `bdschism` run-precheck pytest suite is for model-run validation, not normal software unit testing.

## Configuration and SCHISM wrappers

`bdschism` code should be cognizant of the established configuration system.

Where a package depends on `schimpy`, use `schimpy.schism_yaml` for SCHISM preprocessing configuration rather than introducing another SCHISM-specific YAML mechanism.

`schimpy.schism_yaml` supports include behavior that is intentionally reused in preprocessing workflows.

SCHISM wrappers use the established Dynaconf/settings machinery to avoid hard-wiring executable/version identities, for example preferring a stable utility identity such as `combine_hotstart` rather than a specific executable name.

OmegaConf is used in some packages and workflow descriptions, but `schimpy.schism_yaml` is the preferred SCHISM preprocessor configuration mechanism.

Wrappers may infer simulation context from standard SCHISM files such as `param.nml`, `hgrid.gr3`, or outputs, but inference should not be the only supported interface. Important context should also be supplyable explicitly.

Assume expected SCHISM utilities are on the execution path; do not add elaborate defenses around that assumption.

Link creation should follow the established configuration system.

## Specialized workflows

Task-specific knowledge should live in the appropriate skill rather than growing this file indefinitely.

Examples include:

- hotstart creation and extension
- gates and hydraulic structures
- island inundation
- boundary generation
- run validation

Use those skills for workflow-specific decision rules, prerequisites, edge cases, and examples.
