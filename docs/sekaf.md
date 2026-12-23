# sekaf

sekaf is a linter that detects `assert` statements used for input validation in Python application code.

## Why
Asserts are removed when Python runs with `-O`. A permission check written as an assert then disappears in production. Raising a real exception keeps the check.

## Install
```sh
pipx install sekaf
```

## Usage
```sh
sekaf src/
sekaf --exclude tests app/
```
```python
import sekaf

report = sekaf.runtime_asserts("src")
if report.findings:
    raise SystemExit(report.summary())
```
sekaf returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Running `sekaf src/` on a tree with this mistake prints a line like:
```
src/api/views.py:23  assert user.is_admin used as an access check; removed under python -O
```

## Options
| Flag | What it does |
|---|---|
| `--exclude DIR` | skip test directories |
| `--json` | output findings as JSON |
| `--strict` | flag every assert outside tests |

## In CI
Most teams run sekaf as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. sekaf needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
sekaf:
  stage: test
  script:
    - sekaf src/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.sekaf]`, so local runs and CI use the same settings.
```toml
[tool.sekaf]
exclude = "tests"
json = true
strict = true
```

## Limits
It guesses validation intent from names like user, request and input. Use --strict to see them all.
