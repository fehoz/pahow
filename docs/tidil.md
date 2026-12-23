# tidil

tidil audits XML files for external entity declarations that enable XXE attacks when parsed by default settings.

## Why
Configs and test fixtures sometimes carry a `<!DOCTYPE>` with `SYSTEM` entities copied from old examples. A parser with entity expansion on will then read local files or make network calls. Flagging these early keeps unsafe fixtures out of the repository.

## Install
```sh
pipx install tidil
```

## Usage
```sh
tidil fixtures/
tidil --allow-dtd docs/*.xml
```
```python
from tidil import external_entities

for f in external_entities("fixtures"):
    print(f"{f.path}:{f.line} {f.message}")
```
A non-zero exit from tidil means it detected at least one problem, so a CI step fails without extra glue. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Given a file with the mistake, `tidil fixtures/` reports:
```
fixtures/invoice.xml:3  ENTITY "ext" uses SYSTEM "file:///etc/passwd"; external entities are unsafe
```

## Options
| Flag | What it does |
|---|---|
| `--allow-dtd` | allow internal DTDs without external entities |
| `--exclude GLOB` | skip matching paths |
| `--json` | emit findings as JSON |

## In CI
tidil works well as one step among other linters, because it checks a single thing and says exactly where. Because it only parses the files, tidil gives the same answer on a laptop and on a build server.
```yaml
- name: tidil
  run: tidil fixtures/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.tidil]`, so local runs and CI use the same settings.
```toml
[tool.tidil]
allow_dtd = true
json = true
```

## Limits
It checks files, not the code that parses them. Parameter entities defined in external DTDs are only reported, not followed.
