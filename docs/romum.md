# romum

romum audits `.dockerignore` files that fail to exclude `.git`, `node_modules` or local env files.

## Why
Without these rules, every build sends the whole `.git` history and local secrets to the daemon. Images can end up containing `.env` files with real credentials. A short ignore list fixes both size and leaks.

## Install
```sh
npm install -g romum
```

## Usage
```sh
romum .
romum --require .env,.git,node_modules services/api
```
```typescript
import { missingIgnores } from "romum";

for (const f of await missingIgnores(".")) {
  console.warn(f.rule, f.location, f.message);
}
```
A non-zero exit from romum means it detected at least one problem, so a CI step fails without extra glue. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
When `romum .` meets this mistake, the report reads:
```
.dockerignore: missing pattern for ".env" (found .env and .env.local in build context)
```

## Options
| Flag | What it does |
|---|---|
| `--require LIST` | patterns that must be excluded |
| `--size` | report total context size before and after ignores |
| `--json` | output findings as JSON |

## In CI
Most teams run romum as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. romum needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
romum:
  stage: test
  script:
    - romum .
```

## Configuration
Defaults can live in a `.romumrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "require": ".env,.git,node_modules",
  "size": true,
  "json": true
}
```

## Limits
Negation patterns are evaluated in order, like Docker does. Per-Dockerfile ignore files are supported.
