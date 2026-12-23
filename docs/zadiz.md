# zadiz

zadiz is a linter that detects Dockerfiles that never set a non-root `USER` in the final stage.

## Why
Containers run as root by default, so a bug in the app gives an attacker root inside the container. Many cluster policies now reject such images at deploy time. Adding a `USER` line is simple once the problem is visible.

## Install
```sh
npm install --save-dev zadiz
```

## Usage
```sh
zadiz Dockerfile
zadiz --allow-numeric images/
```
```javascript
import { rootFinalStage } from "zadiz";

const report = await rootFinalStage("Dockerfile");
process.exitCode = report.findings.length ? 1 : 0;
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps zadiz easy to wire into scripts. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Given a file with the mistake, `zadiz Dockerfile` reports:
```
Dockerfile:22  final stage "runtime" has no USER instruction; the container runs as root
```

## Options
| Flag | What it does |
|---|---|
| `--allow-numeric` | accept numeric UIDs only |
| `--base-users FILE` | list base images known to set a user already |
| `--json` | output findings as JSON |

## In CI
zadiz works well as one step among other linters, because it checks a single thing and says exactly where. A first run of zadiz on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: zadiz
      name: zadiz
      entry: zadiz Dockerfile
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.zadizrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "allow_numeric": true,
  "json": true
}
```

## Limits
It cannot see the USER set inside a base image unless you list it. Entrypoints that drop privileges at run time are not detected.
