# kazaf

kazaf checks Python logging config files for handlers that no logger uses and loggers that name missing handlers.

## Why
A `dictConfig` with a typo in a handler name fails at start-up. An unused handler is just dead config that confuses readers. The check validates the whole structure.

## Install
```sh
pip install kazaf
```

## Usage
```sh
kazaf logging.yaml
kazaf --ini logging.ini
```
```python
from kazaf import logging_config

for f in logging_config("logging.yaml"):
    print(f"{f.path}:{f.line} {f.message}")
```
A non-zero exit from kazaf means it detected at least one problem, so a CI step fails without extra glue. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Here is one finding from `kazaf logging.yaml` on a project that has the mistake:
```
logging.yaml:24  logger "app.db" uses handler "file_rotate"; defined handlers are "rotating_file", "console"
```

## Options
| Flag | What it does |
|---|---|
| `--ini` | read fileConfig INI format |
| `--json` | output findings as JSON |
| `--unused` | also list unused formatters |

## In CI
Running kazaf in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. kazaf is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- repo: local
  hooks:
    - id: kazaf
      name: kazaf
      entry: kazaf logging.yaml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.kazaf]`, so local runs and CI use the same settings.
```toml
[tool.kazaf]
ini = true
json = true
unused = true
```

## Limits
Handler classes are not imported, so custom class names are not checked.
