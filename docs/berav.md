# berav

berav is a validator that checks dbt projects for models referenced with `ref()` that do not exist.

## Why
dbt fails at compile time, but only when the whole project is parsed. In big projects people run subsets and miss renamed models. The check resolves every ref and source across the project.

## Install
```sh
pipx install berav
```

## Usage
```sh
berav .
berav --project-dir analytics/
```
```python
import berav

report = berav.missing_refs(".")
if report.findings:
    raise SystemExit(report.summary())
```
Problems make berav exit with 1, and the summary line at the end counts them by rule. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Here is one finding from `berav .` on a project that has the mistake:
```
models/marts/revenue.sql:7  ref('stg_payment') not found (did you mean stg_payments?)
```

## Options
| Flag | What it does |
|---|---|
| `--project-dir DIR` | dbt project root |
| `--sources` | also check source() calls against sources.yml |
| `--json` | output findings as JSON |

## In CI
Because it only parses the files, berav gives the same answer on a laptop and on a build server. berav works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- repo: local
  hooks:
    - id: berav
      name: berav
      entry: berav .
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.berav]`, so local runs and CI use the same settings.
```toml
[tool.berav]
project_dir = "analytics/"
sources = true
json = true
```

## Limits
Refs built with Jinja variables are skipped. Packages are read only if installed in dbt_packages.
