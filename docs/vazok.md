# vazok

vazok checks CSV and JSON data files for dates in ambiguous formats like `03/04/2026`.

## Why
`03/04` means March 4 in the US and April 3 elsewhere. Imports guess and get it wrong for half the rows. The check flags columns where both readings are possible.

## Install
```sh
python -m pip install --user vazok
```

## Usage
```sh
vazok data/*.csv
vazok --columns created,shipped orders.csv
```
```python
from pathlib import Path
from vazok import ambiguous_dates

problems = list(ambiguous_dates(Path("data")))
print(len(problems), "problems")
```
When vazok detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Running `vazok data/*.csv` on a tree with this mistake prints a line like:
```
orders.csv column "shipped": 412 values like 03/04/2026 are ambiguous; no value has a day above 12
```

## Options
| Flag | What it does |
|---|---|
| `--columns LIST` | columns to check |
| `--json` | output findings as JSON |
| `--assume ORDER` | dmy or mdy, to only flag impossible dates |

## In CI
vazok needs no network access and no running services, which makes it safe for locked-down build agents. vazok is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- name: vazok
  run: vazok data/*.csv
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.vazok]`, so local runs and CI use the same settings.
```toml
[tool.vazok]
columns = "created,shipped"
json = true
```

## Limits
Columns are detected by sampling, so mixed columns may be missed.
