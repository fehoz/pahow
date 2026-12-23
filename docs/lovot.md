# lovot

lovot is a linter that detects Parquet files whose schema differs between files in the same dataset folder.

## Why
Query engines read a folder of Parquet files as one table. If one file has `price` as float and another as decimal, reads fail or cast wrongly. The check compares every file's schema with the first.

## Install
```sh
python -m pip install --user lovot
```

## Usage
```sh
lovot data/sales/
lovot --partitioned s3-export/
```
```python
from pathlib import Path
from lovot import schema_drift

problems = list(schema_drift(Path("data/sales")))
print(len(problems), "problems")
```
lovot returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `lovot data/sales/` reports:
```
data/sales/part-0042.parquet: column "price" is double; others use decimal(12,2)
```

## Options
| Flag | What it does |
|---|---|
| `--partitioned` | treat key=value folders as partitions |
| `--json` | output findings as JSON |
| `--order` | also flag column order differences |

## In CI
lovot is quick enough to run on every push, and it only reads files, so it never changes what it audits. lovot needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
lovot:
  stage: test
  script:
    - lovot data/sales/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.lovot]`, so local runs and CI use the same settings.
```toml
[tool.lovot]
partitioned = true
json = true
order = true
```

## Limits
It reads file footers only, so it is fast even on big datasets.
