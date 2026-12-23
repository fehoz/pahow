# nenoz

nenoz checks shell scripts for bash-only syntax in files that start with `#!/bin/sh`.

## Why
On Debian and Alpine, `/bin/sh` is dash or busybox. Arrays, `[[` and `function` keywords then fail. The script works on a Mac and breaks in the container.

## Install
```sh
pip install nenoz
```

## Usage
```sh
nenoz scripts/
nenoz docker/entrypoint.sh
```
```python
import nenoz

report = nenoz.bashisms("scripts")
if report.findings:
    raise SystemExit(report.summary())
```
A non-zero exit from nenoz means it detected at least one problem, so a CI step fails without extra glue. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
A run of `nenoz scripts/` that catches the mistake shows:
```
docker/entrypoint.sh:8  "[[" is not POSIX; /bin/sh may be dash
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--fix-shebang` | change the shebang to bash when bashisms are found |
| `--strict` | also flag local and echo -e |

## In CI
Because it only parses the files, nenoz gives the same answer on a laptop and on a build server. Running nenoz in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- repo: local
  hooks:
    - id: nenoz
      name: nenoz
      entry: nenoz scripts/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.nenoz]`, so local runs and CI use the same settings.
```toml
[tool.nenoz]
json = true
fix_shebang = true
strict = true
```

## Limits
It uses a known list of bash features.
