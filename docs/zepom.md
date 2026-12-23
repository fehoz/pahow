# zepom

zepom checks pytest suites for test functions that never assert or raise.

## Why
A test without an assertion passes no matter what the code does. These often come from copied stubs or a forgotten final line. The check lists them so they can be finished or removed.

## Install
```sh
python -m pip install --user zepom
```

## Usage
```sh
zepom tests/
zepom --helpers check_,expect_ tests/
```
```python
from zepom import empty_tests

for f in empty_tests("tests"):
    print(f"{f.path}:{f.line} {f.message}")
```
zepom exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Given a file with the mistake, `zepom tests/` reports:
```
tests/test_cart.py:61  test_discount_applies has no assert, pytest.raises or mock assertion
```

## Options
| Flag | What it does |
|---|---|
| `--helpers PREFIXES` | treat calls to these helpers as assertions |
| `--json` | output findings as JSON |
| `--skip-marked` | ignore tests marked xfail or skip |

## In CI
Because it only parses the files, zepom gives the same answer on a laptop and on a build server. A first run of zepom on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: zepom
      name: zepom
      entry: zepom tests/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.zepom]`, so local runs and CI use the same settings.
```toml
[tool.zepom]
helpers = "check_,expect_"
json = true
skip_marked = true
```

## Limits
Assertions inside helper functions are only seen if you name them. Snapshot tests count as asserting.
