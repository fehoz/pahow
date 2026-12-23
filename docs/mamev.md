# mamev

mamev validates JSON files for numbers that lose precision when parsed as double-precision floats.

## Why
IDs like `9007199254740993` survive in Python but are rounded in JavaScript and many JSON tools. The rounded value still looks valid, so the bug surfaces as a wrong record rather than an error. The check points at every integer above 2^53 and every overlong decimal.

## Install
```sh
python -m pip install --user mamev
```

## Usage
```sh
mamev exports/*.json
mamev --max-digits 15 fixtures/
```
```python
import mamev

report = mamev.unsafe_numbers("exports/orders.json")
if report.findings:
    raise SystemExit(report.summary())
```
mamev exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Running `mamev exports/*.json` on a tree with this mistake prints a line like:
```
exports/orders.json:1:4521  integer 9007199254740993 exceeds 2^53; JavaScript reads it as ...992
```

## Options
| Flag | What it does |
|---|---|
| `--max-digits N` | flag decimals with more significant digits than N |
| `--keys GLOB` | only check matching keys, such as `*_id` |
| `--json` | output findings as JSON lines |

## In CI
Because it only parses the files, mamev gives the same answer on a laptop and on a build server. A first run of mamev on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: mamev
      name: mamev
      entry: mamev exports/*.json
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.mamev]`, so local runs and CI use the same settings.
```toml
[tool.mamev]
max_digits = 15
json = true
```

## Limits
It reports risk, not actual consumers. Values already stored as strings are ignored.
