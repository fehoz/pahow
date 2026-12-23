# dimup

dimup checks access logs for timestamps in mixed formats or time zones in the same file.

## Why
When two services write to one file, one may use UTC and another local time. Graphs then show events in the wrong order and confuse incident timelines. The check groups lines by timestamp format and offset.

## Install
```sh
pipx install dimup
```

## Usage
```sh
dimup access.log
dimup --sample 50000 /var/log/nginx/*.log
```
```python
from pathlib import Path
from dimup import mixed_time_formats

problems = list(mixed_time_formats(Path("access.log")))
print(len(problems), "problems")
```
dimup returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Given a file with the mistake, `dimup access.log` reports:
```
access.log: 92% of lines use +0000, 8% use +0100 (first at line 18233)
```

## Options
| Flag | What it does |
|---|---|
| `--sample N` | lines to read per file |
| `--json` | output findings as JSON |
| `--formats FILE` | extra timestamp formats |

## In CI
Point dimup at a single file while editing, or at the repository root in CI to audit everything at once. Most teams run dimup as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
dimup:
  stage: test
  script:
    - dimup access.log
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.dimup]`, so local runs and CI use the same settings.
```toml
[tool.dimup]
sample = 50000
json = true
```

## Limits
Lines with no timestamp are counted but not judged.
