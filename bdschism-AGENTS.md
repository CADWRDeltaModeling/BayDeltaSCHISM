# bdschism agent guidance

`bdschism` contains Bay-Delta-specific SCHISM functionality and workflow integration.

Use `bdschism` for application-specific logic and Bay-Delta knowledge that does not belong in the more general `schimpy`, `dms_datastore`, or `vtools` packages.

The repository-level BayDeltaSCHISM guidance remains applicable.

## Package boundaries

Prefer:

- `vtools` for generic time-series algorithms
- `dms_datastore` for time-series repository access and management
- `schimpy` for generally reusable SCHISM preprocessing
- `bdschism` for Bay-Delta-specific workflow, composition, and hard-wired domain knowledge

Do not move generally reusable functionality into `bdschism` merely because a BayDeltaSCHISM workflow currently uses it.

## Dependency policy

- Assume the established scientific Python/tool stack is available.
- Do not program indirect dependencies on HEC-DSS.
- Do not add to the spatial dependency stack without a specific need.
- Do not add to the plotting dependency stack without a specific need.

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
- Keep Bay-Delta policy out of lower-level packages unless it is intrinsically part of their responsibility.

## Configuration

`bdschism` code should be cognizant of the established configuration system.

For SCHISM preprocessing configuration, use `schimpy.schism_yaml` where appropriate rather than introducing another configuration representation.

`schimpy.schism_yaml` includes support for include behavior that is intentionally reused in the preprocessing workflow.

SCHISM utility wrappers use the established Dynaconf/settings machinery to provide stable utility identities rather than hard-wiring executable version names.

Wrappers may infer simulation context from files such as `param.nml`, `hgrid.gr3`, or SCHISM outputs, but important context should also be supplyable explicitly.

Link creation should follow established configuration.

## Command-line interfaces

For commands that operate on data:

- provide a workhorse function where practical so the operation can be used independently of the CLI
- let the CLI or wrapper validate arguments and open external inputs
- provide informative `-h` and `--help`
- use `@click.help_option("-h", "--help")`
- configure logging at the CLI entry point when logging is used

The command suite is hierarchical. When adding commands, check whether registration is required in:

- the local package project configuration
- `__main__.py`
- the higher-level `bdschism` command hierarchy

Remind the user when all three registrations are required.

## Logging

Use the existing `logging_config` machinery.

Logging should normally be configured at the entry point rather than inside reusable workhorse functions.

Common CLI options include:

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

## Data access

Preparation scripts may legitimately know Bay-Delta station identifiers and repository names.

Prefer:

- `read_ts_repo(station_id, param, subloc, repo)` for repository data
- `read_ts(file_or_pattern)` for explicit files or patterns

For continuous data, `force_regular` is normally expected to remain enabled. Diagnose irregularity rather than silently disabling it.

Interfaces and repositories are expected to guarantee regularity; individual scripts should not reimplement this.

Typical repository selection:

- screened repository for continuous flow, EC, and elevation data
- structures repository for gates and barriers

Avoid raw Pandas ingestion when project readers provide handling for flags, missing-value conventions, comments, and metadata.

Scripts may support explicit file acquisition as an alternate path.

## Time-series operations

Use established `vtools` functionality rather than reimplementing common time-series operations.

In particular:

- use the established merge/tiling functions for prioritized merging
- use `cosine_lanczos(..., "40h")` for tidal filtering where appropriate
- use lower-case frequency codes such as `min`, `h`, `d`, and `s`
- use established interval helpers
- use established histogram-conserving interpolation for daily or monthly averages when appropriate

## Testing

- Use `pytest`.
- Use the SCHISM environment for formal or informal testing.
- Mark network-dependent tests as `integration`.
- GitHub Actions should normally exclude integration tests.
- The separate run-precheck pytest suite is for model-run validation, not ordinary software testing.

## Specialized workflows

Consult the relevant BayDeltaSCHISM skill before changing workflow-specific semantics, especially for tasks such as:

- hotstart creation and extension
- gate and hydraulic-structure setup
- island inundation
- boundary generation
- run validation
