# figip

figip audits Kubernetes PodDisruptionBudgets that block every voluntary eviction.

## Why
A PDB with `minAvailable` equal to the replica count lets no pod be evicted. Node drains during upgrades then hang forever. The check compares each budget with the matching workload size.

## Install
```sh
pipx install figip
```

## Usage
```sh
figip k8s/
figip manifests/
```
```python
import figip

report = figip.blocking_budgets("k8s")
if report.findings:
    raise SystemExit(report.summary())
```
figip returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Given a file with the mistake, `figip k8s/` reports:
```
pdb.yaml:7  PodDisruptionBudget api-pdb minAvailable 2 matches Deployment api with replicas 2; drains will block
```

## Options
| Flag | What it does |
|---|---|
| `--hpa` | use HPA minReplicas instead of replicas when present |
| `--json` | output findings as JSON |
| `--percent` | evaluate percentage budgets |

## In CI
figip works well as one step among other linters, because it checks a single thing and says exactly where. A first run of figip on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
figip:
  stage: test
  script:
    - figip k8s/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.figip]`, so local runs and CI use the same settings.
```toml
[tool.figip]
hpa = true
json = true
percent = true
```

## Limits
Replica counts set at run time are not visible. Budgets for StatefulSets are handled the same way.
